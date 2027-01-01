# L1ES for OpenSearch

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Store logs in a smaller [compact form](https://doc.log10x.com/run/transform/#compact) in OpenSearch and search them as the original text.

L1ES has the same query types, REST API and configuration options on OpenSearch as on Elasticsearch. This page holds the OpenSearch steps; the [main README](../README.md) holds the rest.

| | |
|---|---|
| **Version** | 1.0.2 |
| **OpenSearch** | 2.19.0 |
| **Java** | 17+ |
| **License** | MIT |

## Quick Start

### 1. Install the plugin

Download `l1es-plugin-1.0.2.os.2.19.0.zip` from the [1.0.2 release](https://github.com/log-10x/elasticsearch-plugin/releases/tag/v1.0.2), or [build it](#building-from-source). Then install it:

```bash
bin/opensearch-plugin install file:///path/to/l1es-plugin-1.0.2.os.2.19.0.zip
```

Or with Docker:

```dockerfile
FROM opensearchproject/opensearch:2.19.0
COPY l1es-plugin-1.0.2.os.2.19.0.zip /tmp/l1es-plugin.zip
RUN opensearch-plugin install --batch file:///tmp/l1es-plugin.zip
```

### 2. Copy the configuration file into place

From the OpenSearch installation directory:

```bash
mkdir -p config/l1es-plugin
cp plugins/l1es-plugin/config/l1es.yml config/l1es-plugin/l1es.yml
```

The options are listed under [Configuration](../README.md#configuration).

### 3. Start OpenSearch and create the internal indices

```bash
curl -X POST 'http://localhost:9200/_l1es/setup'
```

### 4. Load templates and events

Follow [steps 4 to 6 of the main README](../README.md#4-load-templates). The commands are the same on OpenSearch.

### 5. Search

```bash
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

The original text appears in the `dest` field chosen when the index was registered, such as `decoded_message`.

Use the [L1ES query types](../README.md#query-types), or set the [`l1es_query_rewrite` search pipeline](../README.md#opensearch) to keep standard queries.

## Differences from Elasticsearch

| | Elasticsearch | OpenSearch |
|---|---|---|
| Plugin file | `l1es-plugin-1.0.2.es.8.17.0.zip` | `l1es-plugin-1.0.2.os.2.19.0.zip` |
| Install command | `elasticsearch-plugin install` | `opensearch-plugin install` |
| Base image | `elasticsearch:8.17.0` | `opensearchproject/opensearch:2.19.0` |
| Config path | `config/l1es-plugin/l1es.yml` (auto-copied) | `config/l1es-plugin/l1es.yml` (copy after install) |
| Query rewriting | On by default | Set a search pipeline |
| Security | Disable `xpack.security` for testing | Disable security plugin for testing |

## Building from Source

Needs the Java 17 JDK and Gradle 8.5 or newer. From the repository root:

```bash
./gradlew :opensearch:build -x test
```

The plugin zip is produced at `opensearch/build/distributions/l1es-plugin-1.0.2.os.2.19.0.zip`.

To build both the Elasticsearch and OpenSearch plugins:

```bash
./gradlew build -x test
```

### Try it in a container

```bash
docker run -d --name l1es-opensearch \
  -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "DISABLE_SECURITY_PLUGIN=true" \
  opensearchproject/opensearch:2.19.0

# Install plugin
docker cp l1es-plugin-1.0.2.os.2.19.0.zip l1es-opensearch:/tmp/
docker exec l1es-opensearch opensearch-plugin install --batch file:///tmp/l1es-plugin-1.0.2.os.2.19.0.zip

# Copy the configuration file into place
docker exec l1es-opensearch mkdir -p /usr/share/opensearch/config/l1es-plugin
docker exec l1es-opensearch cp /usr/share/opensearch/plugins/l1es-plugin/config/l1es.yml \
  /usr/share/opensearch/config/l1es-plugin/l1es.yml

docker restart l1es-opensearch
```

## Troubleshooting

### Queries return 0 results

Look in the OpenSearch logs for `Got null settings, falling back to default`. It means `config/l1es-plugin/l1es.yml` is missing. Copy the file as in [step 2](#2-copy-the-configuration-file-into-place) and restart.

### The plugin does not load

```bash
curl http://localhost:9200/_l1es
```

The response should include `"l1es": "1.0.2"`. If the endpoint is not found, check the OpenSearch startup logs for plugin loading errors.

## License

This repository is licensed under the [MIT License](../LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. [Pricing](https://www.log10x.com/pricing)

## Support

- Open an issue on [GitHub](https://github.com/log-10x/elasticsearch-plugin/issues)
- Contact the Log10x team at [support@log10x.com](mailto:support@log10x.com)
