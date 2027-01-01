# Changelog

## 1.0.2 (2026-11-17)

- These now expand exactly as written:
  - Windows events that keep the CR of a CR LF line end
  - an epoch timestamp with a fraction, with its dot and zeros: milliseconds (`1705313472123.456`) and seconds (`1723042099.699`, as in Linux audit records)
  - a CR alone inside a multi-line event, and a timestamp right before a CR
  - a `$` that follows a `/` in the original text (`"http://$($json.host)"`)
- `match_phrase` finds a phrase that lies partly or wholly inside a value
- A word cut between template text and a value (`index.aspx` in `index.$` with the value `aspx?id`) is found by phrase search
- An event whose template hash ends in a digit and whose first value starts with one is found by its hash
- User guide: map the compact field with `,` as a break between terms; the loader strips only the line break

## 1.0.1 (2026-10-25)

- `GET _l1es` on OpenSearch names OpenSearch and its version

## 1.0.0 (2026-03-20)

- Upgrade `log10x-decoder-core` to 1.0.0

## 0.9.0 (2026-02-25)

Initial public release.

- **Elasticsearch 8.17.0** and **OpenSearch 2.19.0** support
- Custom query types: `l1es_match`, `l1es_match_phrase`, `l1es_multi_match`
- Standard `match`, `match_phrase` and `multi_match` queries from Kibana work against compact data
- Compact fields in `_source` are expanded in search responses, so Discover and document views display the original log text
- Search results return the expanded text
