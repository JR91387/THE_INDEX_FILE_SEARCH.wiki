# Guide

Everyday use, in the order you will need it. Every command has `-h`.

## Scan

```bash
the-index scan                 # run the collectors, record what changed, write the pages
the-index scan --measure-all   # measure every folder now (normally folders are measured in rotation)
```

Collectors are plain scripts: folders and their sizes, files and document titles, scheduled jobs (cron, systemd,
launchd, Task Scheduler), containers, backups and filesystems.

## The front page

```bash
the-index status
```

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/term-status_v1.png" width="720" alt="the-index status in a terminal: scan health, open changes, backups, blind spots"></p>

The same page is written as Markdown (`index.md` and one page per section) and as one HTML file,
`the_index.html`, after every scan.

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/front-page_v1.png" width="720" alt="the_index.html front page"></p>

## Find folders and documents

```bash
the-index find tax return                       # names, words inside names, titles, front matter
the-index find report --tag taxes --author alice
the-index find invoice --ext pdf --kind file
```

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/term-find_v1.png" width="720" alt="the-index find garden notes: the Garden notes document with its path, size, title and author"></p>

On the pages, press **Ctrl-K** (or `/`) to search the same way.

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/finder_v1.png" width="720" alt="The Ctrl-K finder on the HTML page: typing garden lists the garden-planner project and garden folders"></p>

`the-index search TERM` is the ranked search over everything else in the catalog (jobs, containers, backups,
changes); `--json` for scripts.

## What changed

```bash
the-index changes                 # last 7 days, first-scan sightings left out
the-index changes --since 12h
the-index changes --documents     # documents: new, retitled, gone
```

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/term-changes_v1.png" width="720" alt="the-index changes listing an expected, an unreviewed and a suspicious change"></p>

Each change gets a class, first match wins: **expected** (you declared it), **routine** (first scan, or only
noisy fields moved), **suspicious** (a rule hit, such as a backup that shrank by half) or **unreviewed**.

## Declare and review

```bash
the-index declare add --key 'crontab:alice:*' --change new --reason 'new photo sync' --by alice --expires 7d
the-index declare list
the-index review 42 --by alice --note 'checked, fine'
```

A declared change shows up as expected instead of being flagged.

## The review page

```bash
the-index serve      # page on 127.0.0.1 with search and review; open the printed link (Ctrl+C stops)
```

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/review_v1.png" width="720" alt="The served review page: the Changes section with a Mark reviewed button on each open change"></p>

## Folders and space

```bash
the-index tree /srv/data --depth 2    # where the space is, biggest first
the-index projects                    # folders holding AGENTS.md, CLAUDE.md and other agent files
```

## Live updates

```bash
the-index watch      # optional: keep the file index current as files change (quiet, low priority)
```

New files show in `find` within about a second. The scheduled scan stays the safety net. Linux uses inotify;
the macOS (FSEvents) and Windows (ReadDirectoryChangesW) watchers are written but not yet tried on real machines.

## Offline drives

```bash
the-index catalog import LIST.efu --name usb-2019   # an Everything file list, or our JSON Lines
```

`find` then shows those files with `offline: true`.
