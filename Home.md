<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/banner_v2.png" width="760" alt="THE INDEX: a catalog your AI can search, what is on your machines and what changed"></p>

# THE INDEX wiki

Welcome to the THE_INDEX_FILE_SEARCH wiki. THE INDEX keeps one small catalog of what exists on your machines
(folders, documents, scheduled jobs, containers, backups) and tells you what changed since last time.

**[Repository](https://github.com/JR91387/THE_INDEX_FILE_SEARCH)** · [README](https://github.com/JR91387/THE_INDEX_FILE_SEARCH#readme) · [Changelog](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/CHANGELOG.md)

> Status: pre-alpha. Linux is tested; macOS and Windows code exists but has not been tried on a real machine yet.

## Start here

| Page | What it covers |
|---|---|
| [Install](Install) | pip, the single-file build, the Windows zip, daily schedules |
| [Guide](Guide) | Everyday use: scan, status, find, changes, review, pages, watch |
| [FAQ](FAQ) | Platforms, blind spots, why nothing is deleted, privacy, speed |
| [AI agents](AI-Agents) | The MCP server and `--json` for assistants |
| [Fleet](Fleet) | Several machines, one catalog: collect, inbox, ssh pull |
| [Configuration](Configuration) | The config file, the keys you are most likely to change |
| [Performance](Performance) | Measured speed and how to measure your own machine |
| [Development](Development) | Repo layout, tests, rules for contributors |

## Quick start

```bash
pip install git+https://github.com/JR91387/THE_INDEX_FILE_SEARCH.git
the-index scan
the-index find tax return
```

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/front-page_v1.png" width="720" alt="The front page: scan health, changes to review, backups, blind spots and the biggest folders"></p>
