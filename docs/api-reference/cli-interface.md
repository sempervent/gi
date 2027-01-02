# CLI Interface

The installed command is `gi`. Help text is the source of truth:

```bash
gi --help
gi main --help
gi list --help
gi search --help
gi show --help
gi doctor --help
```

## Invocation

Combining templates uses the `main` subcommand and a single templates string:

```bash
gi main python,rust -o /tmp/gi-python-rust.gitignore --force
```

`gi python` is not a command. `gi main python rust` fails with `Got unexpected extra argument (rust)`.

## Options on `gi main`

From `gi main --help`:

- `-o` / `--output`
- `-a` / `--append`
- `-f` / `--force`
- `--no-cache`
- `--update-index`
- `--from`
- `--no-auto-detect`

`gi list`, `gi search`, `gi show`, and `gi doctor` accept only `--help` besides their required arguments.

## Exit behavior observed in review

| Action | Result |
| --- | --- |
| Successful combine | Exit 0, prints `Created` and the template list |
| Unknown subcommand such as `gi python` | Exit 2 |
| Missing template while combining | Exit 1 if no template succeeded |
| Overwrite declined | Exit 1, original file kept |
| `gi --version` | Exit 2, `No such option: --version` |

The CLI does not document a stable table of exit codes beyond Typer's usage errors. Scripts should check the process status and the output file.

## Related pages

- [Commands](../user-guide/commands.md)
- [Python API](python-api.md)
- [Configuration Options](configuration-options.md)
