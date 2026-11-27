# Install

THE INDEX needs Python 3.11 or newer and nothing else: it uses the standard library only.

## pip (Linux, macOS, Windows)

```bash
pip install git+https://github.com/JR91387/THE_INDEX_FILE_SEARCH.git     # or, from a checkout: pip install .
the-index scan
```

The first `scan` creates the database, runs the collectors and writes the pages. Without installing, run it from
a checkout with `PYTHONPATH=src python3 -m theindex scan`.

## Single file

Build one runnable file (standard library only, no install step):

```bash
python3 tools/build_zipapp.py
python3 dist/the-index.pyz scan
```

On first run it unpacks its code into your cache folder (`~/.cache/the-index/`), then runs from there.

## Windows zip

```bash
python tools/build_windows.py --download 3.12.8
```

This builds `the-index-windows.zip` and checks the SHA-256 that python.org publishes for the download. Unzip it
anywhere and run `the-index.cmd scan` in a terminal. It carries Python's official embeddable package, so nothing
needs installing. (Not yet tried on a real Windows machine.)

## Run it daily

```bash
the-index schedule            # install the daily background run
the-index schedule --print    # only show what would be installed
the-index schedule --remove   # undo it
```

| OS | What `schedule` installs |
|---|---|
| Linux | `the-index.service` and `.timer` under `~/.config/systemd/user/`: daily, low CPU and disk priority, random delay up to 1 h, catches up after downtime. Without a systemd user session it prints a crontab line instead. |
| macOS | A LaunchAgent in `~/Library/LaunchAgents` |
| Windows | A Task Scheduler task for the current user (no admin, low priority) |

After every `scan` the Markdown pages (`index.md` first) and `the_index.html` are written to `pages_dir`; you
never need to run `pages` by hand. Set `pages_on_scan = false` to turn that off.
`schedule --watch` also installs the optional live watcher (see [Guide](Guide#live-updates)).

## Folders your user cannot read

Unreadable folders are listed as blind spots. To measure them anyway, an optional root step installs a narrow
sudoers rule: see [`contrib/README.md`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/contrib/README.md).

## Launchers

Plugins for [Flow Launcher](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/tree/main/contrib/flow_launcher) (Windows) and
[Albert](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/tree/main/contrib/albert) (Linux, macOS): type `ix` and words to find folders and documents.
