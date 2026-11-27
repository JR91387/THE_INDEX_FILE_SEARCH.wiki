# Fleet

Several machines, one catalog. One machine, the **hub**, holds the SQLite database and is its only writer.
The others, **members**, collect and send.

<p align="center"><img src="https://raw.githubusercontent.com/JR91387/THE_INDEX_FILE_SEARCH/main/docs/assets/fleet_v1.png" width="720" alt="Members run the-index collect and send payloads; the hub pulls them over ssh or reads a shared inbox folder into one catalog"></p>

## Shared inbox folder

On each member:

```toml
[inbox]
dir = "/srv/data/the-index-inbox"
role = "member"
```

`the-index collect` (scheduled with `the-index schedule --role member`) writes each payload into the inbox
atomically. On the hub, `role = "hub"` makes every `scan` ingest the inbox too. Ingested files move to
`done/YYYY-MM/`, unreadable ones to `bad/`; nothing is deleted, and ingesting the same payload twice does nothing.

## ssh pull

No shared folder needed: the hub fetches from members over ssh with your own keys.

```toml
[[pull]]
host = "alice@host-b"
```

`the-index pull` (and every `scan` on a hub) runs `ssh -o BatchMode=yes HOST the-index collect --out -`. It
never prompts; an unreachable host becomes one blind spot for that host and the run continues. THE INDEX must be
installed on the member, which keeps its own scan state.

## How machines are told apart

A device is keyed by a hash of the OS machine id, so renaming a machine does not create a new one. Network
mounts are never walked: each disk is indexed once, by the machine it belongs to.

Details: [`docs/DESIGN.md` → Fleet](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/docs/DESIGN.md#fleet) and
[`docs/CONFIG.md`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/docs/CONFIG.md).
