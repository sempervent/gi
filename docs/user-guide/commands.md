# Commands

This is the CLI reference for `gi` 1.0.1. Every flag below appears in `gi --help` or the matching subcommand help. The tool does not implement `--version`, `--dry-run`, `--verbose`, JSON output, or category filters.

## Global usage

```text
gi [OPTIONS] COMMAND [ARGS]...
```

Global options from `gi --help`:

| Option | Meaning |
| --- | --- |
| `--help` | Show help and exit |
| `--install-completion` | Install completion for the current shell |
| `--show-completion` | Show the completion script |

Subcommands: `main`, `list`, `search`, `show`, `doctor`.

## `gi main`

Combine templates into one file.

```text
gi main [OPTIONS] [TEMPLATES]
```

`TEMPLATES` is one string. Use commas or quotes:

```bash
gi main python,rust -o /tmp/gi-python-rust.gitignore --force
gi main "python rust" -o /tmp/gi-python-rust.gitignore --force
```

If `TEMPLATES` is omitted, `gi main` auto-detects. On the macOS machine used for this review it selected `macOS`, `Node`, and `Python`. Pass `--no-auto-detect` to require an explicit list.

| Option | Meaning | Default |
| --- | --- | --- |
| `-o`, `--output PATH` | Output file | `.gitignore` in the current directory |
| `-a`, `--append` | Keep existing file contents and add new sections | off |
| `-f`, `--force` | Overwrite without prompting | off |
| `--no-cache` | Fetch templates again instead of reading the cache first | off |
| `--update-index` | Refresh the template index before combining | off |
| `--from TEXT` | Override the raw template base URL | github/gitignore HEAD |
| `--no-auto-detect` | Do not guess templates when none are named | off |

Without `--force`, an existing output file prompts `Overwrite? [y/N]`.

`--from` changes the raw download base. The index still comes from the GitHub API for `github/gitignore`. A local HTTP server that served `Python.gitignore` and `Rust.gitignore` from `tests/fixtures/` worked with:

```bash
gi main python,rust -o /tmp/from-fixtures.gitignore --force --from http://127.0.0.1:8766 --no-cache
```

That fixture run wrote `*.py[cod]`, matching the pinned Python fixture rather than the live `*.py[codz]` line.

## `gi list`

```bash
gi list
```

Prints a table of template names and a total. It has no filter flags. After a successful index fetch, the table listed short names: `JetBrains`, `VisualStudioCode`, and `macOS` rather than `Global/...` paths. Every row used the category label `Language/Framework`.

## `gi search`

```bash
gi search QUERY
```

Case-insensitive substring match on the names from `gi list`. `gi search python` returned `Python`. `gi search studio` returned four names, including `VisualStudioCode`.

## `gi show`

```bash
gi show TEMPLATE
```

Prints one template. Official names from the index work, including `Python`, `JetBrains`, and `Global/JetBrains`. Aliases are not resolved here: `gi show vscode` and `gi show jetbrains` failed, while `gi main vscode` succeeded.

## `gi doctor`

```bash
gi doctor
```

Prints cache directory, index metadata, cached files, and a live fetch of the Python template.

## Deduplication and comments

When two templates contain the same rule, the combined file keeps the first occurrence. A comment block immediately above a rule is kept or dropped with that rule. Section markers look like `###> Python.gitignore` and `###< Python.gitignore`.

See [Templates](templates.md) for order and aliases, and [Configuration](configuration.md) for cache locations.
