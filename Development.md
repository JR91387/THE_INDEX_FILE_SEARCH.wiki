# Development

```bash
git clone https://github.com/JR91387/THE_INDEX_FILE_SEARCH.git
cd THE_INDEX_FILE_SEARCH
python3 -m unittest discover -s tests
ruff check .
```

## Layout

```text
src/theindex/             engine: db, config, ingest, classify, declare, cli
src/theindex/schema/      SQL migrations, seeds, views (the rules live in SQL)
src/theindex/icons/       SVG status and content-type icons (loaded into the DB)
src/theindex/collectors/  standalone scripts that print JSON (run locally or over ssh)
examples/                 sample config, purposes and links files
docs/                     design, config reference, AI guide, performance
tests/                    unittest suite
contrib/                  optional root folder scanner, launcher plugins
```

Rules, setup and pull requests: [`CONTRIBUTING.md`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/CONTRIBUTING.md). AI coding agents:
[`AGENTS.md`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/AGENTS.md). Design: [`docs/DESIGN.md`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/docs/DESIGN.md).
