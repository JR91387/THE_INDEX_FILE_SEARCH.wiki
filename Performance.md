# Performance

Measured on one Linux machine (10 CPUs, Python 3.14) with a synthetic tree of 1 million files in 49 000 folders,
warm cache:

| What | Time | Target |
|---|---|---|
| `find`, in-process / MCP, p95 | 12.5 ms | ≤ 15 ms |
| `find`, command line, p95 | 51.6 ms | ≤ 60 ms |
| Rescan, nothing changed | 4.0 s | ≤ 5 s |
| Rescan, 1 % of folders changed | 4.1 s | ≤ 8 s |
| First scan (with 20 000 document titles) | 30.6 s | ≤ 6.3 s (missed) |
| `watch`: new file visible in `find` | 1.27 s | ≤ 3 s |
| Database size | ~200 bytes per file | ≤ 200 |

## Measure your own machine

```bash
the-index bench --files 100000     # builds a temporary synthetic tree; nothing is sent anywhere
```

It prints one table and can write JSON (`--out`). Numbers from macOS, Windows and spinning disks are the most
useful next step.

Method, every change that was kept or reverted, and the ranked next steps:
[`docs/PERFORMANCE.md`](https://github.com/JR91387/THE_INDEX_FILE_SEARCH/blob/main/docs/PERFORMANCE.md).
