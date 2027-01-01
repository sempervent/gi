# Configuration

`gi` 1.0.1 has no configuration file and does not read `GI_CACHE_DIR`, `GI_TIMEOUT`, `GI_OFFLINE`, or similar variables. Behavior comes from CLI flags and the platform cache directory.

## Cache location

The cache directory is chosen by `platformdirs`.

Verified on macOS:

```text
~/Library/Caches/gi
```

A first-use run created `index.json` plus one file per successfully cached template, for example `Python.gitignore` and `Rust.gitignore`.

Linux typically uses `~/.cache/gi`. Confirm the actual path with:

```bash
gi doctor
```

The index is treated as stale after 24 hours. If a refresh fails and a cached index exists, the stale index is reused.

## What is cached

Root templates such as Python and Rust were written to the cache and reused offline.

Templates whose resolved path includes `Global/`, including `VisualStudioCode` and `macOS`, were fetched successfully online but were not present in the cache afterward. An offline `gi main vscode` failed even after a successful online fetch. Do not rely on editor or OS templates being available offline.

`--no-cache` skips the initial cache read. If the later network fetch fails and a cache file still exists, the fetcher falls back to that file. That fallback helped a cached Python template; it cannot help a Global template that was never stored.

## Output file

| Situation | Behavior |
| --- | --- |
| Default path | Writes `.gitignore` in the current directory |
| `-o PATH` | Writes `PATH`, creating parent directories if needed |
| File exists, no `--force` | Prompts `Overwrite? [y/N]` |
| `--force` | Overwrites |
| `--append` | Keeps existing text and adds new generated sections |

Generate to a temporary path when you want to inspect the result first:

```bash
gi main python,rust -o /tmp/gi-python-rust.gitignore --force
git diff --no-index -- /dev/null /tmp/gi-python-rust.gitignore
```

## Network

First use needs GitHub. After Python and Rust were cached, `gi list` and `gi main python,rust` succeeded with HTTPS blocked through an unreachable proxy. Uncached names failed.

`--update-index` on `gi main` refreshes the index before combining.

## Offline example

After a successful online fetch of Python and Rust:

```bash
gi main python,rust -o /tmp/gi-offline.gitignore --force
```

That command succeeded offline in the review environment. `gi main go` failed offline because `Go.gitignore` was not cached.

Next: [Commands](commands.md) and [Advanced Usage](advanced-usage.md).
