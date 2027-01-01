# L1ES: Elasticsearch Plugin for Log10x

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Store logs in a smaller [compact form](https://doc.log10x.com/run/transform/#compact) in Elasticsearch or OpenSearch and search them as the original text. Kibana `match`, `match_phrase` and `multi_match` queries work without changes.

Runs on Elasticsearch 8.17.0 and OpenSearch 2.19.0. Elasticsearch 9.3 and later store templates natively with the `pattern_text` field type.

> **Blog:** [Cutting Elasticsearch log storage roughly in half without changing queries](https://www.log10x.com/blog/cutting-elasticsearch-log-storage/?utm_source=github&utm_medium=readme&utm_campaign=elasticsearch-plugin&utm_content=blog). How Elasticsearch stores fewer bytes and still returns the original log lines.

| | |
|---|---|
| **Version** | 1.0.2 |
| **Elasticsearch** | 8.17.0 |
| **OpenSearch** | 2.19.0 |
| **Java** | 17+ |
| **License** | MIT |

## How It Works

Log10x compacts log events into two parts:

1. **Templates**: the recurring structure, with `$` placeholders for variable values
2. **Encoded events**: a compact representation in the form `~<template-hash>,<value1>,<value2>,...`

L1ES stores the templates in an internal index and, at query time:

1. Matches your search terms against the template patterns
2. Finds compact events that use matching templates
3. Decodes each result back to the original log line
4. Returns the expanded content in a field you specify

L1ES searches the original content in two ways:

1. **Custom query types** (`l1es_match`, `l1es_match_phrase`, `l1es_multi_match`): explicit queries for compact fields
2. **Query rewriting**: standard `match`, `match_phrase` and `multi_match` queries from Kibana work as they are

## Quick Start

### 1. Download or Build the Plugin

The [1.0.2 release](https://github.com/log-10x/elasticsearch-plugin/releases/tag/v1.0.2) carries the two zips: `l1es-plugin-1.0.2.es.8.17.0.zip` for Elasticsearch and `l1es-plugin-1.0.2.os.2.19.0.zip` for OpenSearch. To build from source:

```bash
./gradlew build
```

This produces the plugin zip at `build/distributions/l1es-plugin-1.0.2.es.8.17.0.zip`. See [Building from Source](#building-from-source) for prerequisites and alternative build methods.

### 2. Install the Plugin

```bash
bin/elasticsearch-plugin install file:///path/to/l1es-plugin-1.0.2.es.8.17.0.zip
```

Or with Docker:

```dockerfile
FROM docker.elastic.co/elasticsearch/elasticsearch:8.17.0
COPY l1es-plugin-1.0.2.es.8.17.0.zip /tmp/l1es-plugin.zip
RUN elasticsearch-plugin install --batch file:///tmp/l1es-plugin.zip
```

### 3. Initialize the Plugin

After Elasticsearch starts:

```bash
curl -X POST 'http://localhost:9200/_l1es/setup'
```

This creates the internal indices (`l1es_dml` for template storage, `l1es_dml_indices` for field mappings).

### 4. Load Templates

Bulk-load your template file (one JSON object per line) into the `l1es_dml` index:

```bash
# Each line of templates.json: {"templateHash":"<hash>","template":"<pattern>"}
# Convert to bulk format and load:
while IFS= read -r line; do
  hash=$(echo "$line" | python3 -c "import sys,json; print(json.load(sys.stdin)['templateHash'])")
  pattern=$(echo "$line" | python3 -c "import sys,json; print(json.dumps(json.load(sys.stdin)['template']))")
  printf '{"index":{"_index":"l1es_dml","_id":"%s"}}\n{"pattern":%s}\n' "$hash" "$pattern"
done < templates.json > /tmp/bulk_templates.ndjson

curl -X POST 'http://localhost:9200/_bulk' \
  -H 'Content-Type: application/x-ndjson' \
  --data-binary @/tmp/bulk_templates.ndjson
```

### 5. Register the Encoded Field

Tell L1ES which index and field contain compact data:

```bash
curl -X POST 'http://localhost:9200/_l1es/add-dml-index' \
  -H 'Content-Type: application/json' \
  -d '{
    "index_name": "my-logs",
    "source": "message",
    "dest": "decoded_message"
  }'
```

- `index_name`: your data index
- `source`: the field containing compact events
- `dest`: the field name for expanded output (defaults to `source` if omitted)

### 6. Load Encoded Data

Index your compact log events into the data index as usual:

```bash
curl -X POST 'http://localhost:9200/my-logs/_bulk' \
  -H 'Content-Type: application/x-ndjson' \
  --data-binary @encoded_events.ndjson
```

### 7. Search

Use L1ES query types to search the expanded content:

```bash
# Phrase search
curl -X POST 'http://localhost:9200/my-logs/_search' \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "l1es_match_phrase": {
        "message": {
          "query": "Accounting service started"
        }
      }
    },
    "fields": ["message"]
  }'
```

Include the source field in `fields` to get the expanded text back. It appears in the `decoded_message` field (or whatever you specified as `dest`).

## Kibana Support

When `query_rewrite_enabled` is `true` (the default), L1ES converts standard `match`, `match_phrase` and `multi_match` queries to their L1ES equivalents. Queries on fields that are not compact run as standard Elasticsearch queries.

When `source_decoding_enabled` is `true` (the default), L1ES decodes compact fields in `_source` for all search responses on registered indices. Kibana document views, Discover and dashboards display the original log text.

With both on:

- Discover searches match the original log content, and documents display it
- Visualizations, filters and saved searches built on those query types work unchanged
- The KQL query `message: "error" AND message: "database"` matches the original text
- Alerting rules built on those query types fire on the original log text

### Turn off query rewriting

To use only the explicit `l1es_*` query types, set in `config/l1es-plugin/l1es.yml`:

```yaml
flags:
  query_rewrite_enabled: false
  source_decoding_enabled: false
```

### OpenSearch

On OpenSearch, query rewriting runs in a search pipeline. Create a search pipeline with the `l1es_query_rewrite` processor and set it as the default search pipeline of each registered index:

```bash
curl -X PUT 'http://localhost:9200/_search/pipeline/l1es_query_rewrite' \
  -H 'Content-Type: application/json' \
  -d '{"request_processors": [{"l1es_query_rewrite": {}}]}'

curl -X PUT 'http://localhost:9200/my-logs/_settings' \
  -H 'Content-Type: application/json' \
  -d '{"index.search.default_pipeline": "l1es_query_rewrite"}'
```

## Query Types

L1ES provides three query types that mirror standard Elasticsearch queries:

### l1es_match

Token-based search. Supports `AND`/`OR` operators.

```json
{
  "l1es_match": {
    "message": {
      "query": "error database",
      "operator": "AND"
    }
  }
}
```

Parameters: `query` (required), `operator`, `analyzer`, `fuzziness`, `prefix_length`, `max_expansions`, `minimum_should_match`, `fuzzy_rewrite`, `fuzzy_transpositions`, `lenient`, `zero_terms_query`, `auto_generate_synonyms_phrase_query`.

### l1es_match_phrase

Exact phrase search. Tokens must appear in order.

```json
{
  "l1es_match_phrase": {
    "message": {
      "query": "service started successfully",
      "slop": 0
    }
  }
}
```

Parameters: `query` (required), `analyzer`, `slop`, `zero_terms_query`.

### l1es_multi_match

Search across multiple fields.

```json
{
  "l1es_multi_match": {
    "query": "connection timeout",
    "fields": ["message", "error_log"],
    "operator": "AND"
  }
}
```

Parameters: `query` (required), `fields`, `type` (best_fields, most_fields, phrase, phrase_prefix), `operator`, `analyzer`, `slop`, `fuzziness`, `prefix_length`, `max_expansions`, `minimum_should_match`, `fuzzy_rewrite`, `tie_breaker`, `lenient`, `zero_terms_query`, `auto_generate_synonyms_phrase_query`, `fuzzy_transpositions`.

## REST API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `_l1es` | GET | Plugin info (version, description) |
| `_l1es/setup` | POST | Create internal indices |
| `_l1es/cleanup` | POST | Remove internal indices |
| `_l1es/add-dml-index` | POST | Register compact field mapping |
| `_l1es/remove-dml-index` | POST | Unregister compact field mapping |

## Configuration

The plugin configuration is in `config/l1es-plugin/l1es.yml` (deb and rpm: `/etc/elasticsearch/l1es-plugin/l1es.yml`):

```yaml
flags:
  enabled: true                      # Master switch
  decoding_enabled: true             # Enable fetch sub-phase decoding
  match_query_enabled: true          # Enable l1es_match
  match_pharse_query_enabled: true   # Enable l1es_match_phrase
  multi_match_query_enabled: true    # Enable l1es_multi_match
  query_rewrite_enabled: true        # Rewrite standard queries for Kibana
  source_decoding_enabled: true      # Decode compact fields in _source responses

encoder:
  hasEncodedLinePrefix: true         # Encoded lines start with a prefix character
  encodedLinePrefix: "~"             # The prefix character
  valueSeperator: ","                # Separator between values in compact lines

dmldb:
  indicesIndexNumberOfShards: 1      # Shards for l1es_dml_indices
  indicesIndexNumberOfReplicas: 1    # Replicas for l1es_dml_indices
  dmlIndexNumberOfShards: 1          # Shards for l1es_dml
  dmlIndexNumberOfReplicas: 1        # Replicas for l1es_dml
  dmlSizeToSearch: 10000             # Max templates to scan per query
```

The encoder values above match the standard Log10x output. Keep this file in place: without it, compact events are not recognized.

## Building from Source

### Prerequisites

- Java 17 (JDK)
- Gradle 8.5+

All dependencies (including `log10x-decoder-core`) are resolved automatically from Maven Central.

### Build

```bash
./gradlew build
```

The plugin zip is produced at `build/distributions/l1es-plugin-1.0.2.es.8.17.0.zip`.

### Build with Docker (if your local Java version is incompatible)

```bash
docker run --rm \
  -v "$(pwd)":/project \
  -v "$HOME/.m2":/root/.m2 \
  -w /project \
  eclipse-temurin:17-jdk \
  ./gradlew build
```

### Docker Image

```bash
docker build -t l1es:8.17.0 .
docker run -d --name l1es -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  l1es:8.17.0
```

## Install on OpenSearch

Installing and building on OpenSearch is covered in [opensearch/README.md](opensearch/README.md).

## Documentation

- [User guide](USER-GUIDE.md): the full walkthrough, with load scripts and troubleshooting
- [Log10x Documentation](https://doc.log10x.com)
- [Receiver Documentation](https://doc.log10x.com/apps/receiver/)
- [Compact & Expand](https://doc.log10x.com/run/transform/#compact)

## License

This repository is licensed under the [MIT License](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. [Pricing](https://www.log10x.com/pricing)

## Contributing

Open a pull request against this repository.

## Support

For issues and feature requests:
- Open an issue on [GitHub](https://github.com/log-10x/elasticsearch-plugin/issues)
- Contact the Log10x team at [support@log10x.com](mailto:support@log10x.com)
