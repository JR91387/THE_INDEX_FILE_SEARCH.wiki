# Configuration

Every key is optional. The file is TOML at `$XDG_CONFIG_HOME/the-index/config.toml` (usually
`~/.config/the-index/config.toml`), or pass `--config PATH`. A bad value stops with one `error:` line naming the key.

The keys most people change:

```toml
[paths]
db_path = "~/.local/share/the-index/index.db"
pages_dir = "~/.local/state/the-index/pages"

[device]
name = "host-a"

[filetree]
roots = ["/srv/data", "/home/alice"]

[watch]
enabled = false        # true: run the live watcher as a user service

[serve]
port = 8765
```

Full reference, every section and default: [`docs/CONFIG.md`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/docs/CONFIG.md). An annotated sample:
[`examples/config.example.toml`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/examples/config.example.toml). Hand-written purposes and links files:
[`examples/`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/tree/main/examples).
