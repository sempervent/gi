# Configuration Options

`gi` 1.0.1 does not load a config file and does not read custom `GI_*` variables. The options that exist are CLI flags.

## Real options

See `gi main --help` for:

- `--output` / `-o`
- `--append` / `-a`
- `--force` / `-f`
- `--no-cache`
- `--update-index`
- `--from`
- `--no-auto-detect`

There is no `--version`, `--dry-run`, `--verbose`, `--cache-dir`, or `gi cache` command.

## Cache directory

Call `gi doctor` or, from Python:

```python
from gi.util import get_cache_dir
print(get_cache_dir())
```

On macOS that path was `~/Library/Caches/gi`.

## Network

The fetcher uses `requests` with retries. Standard proxy variables such as `HTTPS_PROXY` affect those requests because they are ordinary HTTP calls. An unreachable proxy was enough to simulate offline mode during review.

## Output

Default output is `.gitignore`. Prefer `-o` with a temporary path when you need to inspect the generated file before replacing project rules.

Details and verified cache limits: [Configuration](../user-guide/configuration.md).
