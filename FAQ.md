# FAQ

**Is it ready?** Pre-alpha. Linux is tested every change; the macOS and Windows code exists and is unit-tested
but has not run on a real machine yet. Reports from either are very welcome.

**What does it need?** Python 3.11 or newer. No other packages, ever: the standard library only.

**Does anything leave my machine?** No. No telemetry, no network calls except ones you set up (ssh to machines
you name, a python.org download for the Windows build). It stores names, sizes, dates, titles and front matter,
never file contents. See [PRIVACY.md](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/PRIVACY.md).

**Does it spend AI tokens?** No. The collectors are plain scripts. An AI agent only reads the finished catalog,
if you connect one.

**Why is nothing ever deleted?** So history stays. A folder, job or file that disappears is marked retired with
the run that saw it go; if it comes back, the history shows that too. The database refuses DELETE.

**What is a blind spot?** Something the scan could not see: a folder it may not read, a machine it could not
reach, a network mount it does not walk. They are listed on the front page instead of being silently skipped,
so "not in the index" never quietly means "does not exist".

**A folder I cannot read: what happens?** Its name is recorded as a blind spot and the run continues. If the
folder can be listed but not entered, its files are listed by name. Losing access later never looks like the
files were deleted.

**How fast is it?** On one Linux machine with 1 million files: `find` answers in about 12 ms in-process and
52 ms from the command line, a rescan takes about 4 s. See [Performance](Performance).

**Can it cover several machines?** Yes: one hub holds the catalog, members send theirs. See [Fleet](Fleet).

**Where is the database?** `$XDG_DATA_HOME/the-index/index.db` by default (`~/.local/share/the-index/`).
Change it with `db_path` or `--db`. See [Configuration](Configuration).

**How do I remove it?** `the-index schedule --remove`, then delete the database file and the pages folder.
