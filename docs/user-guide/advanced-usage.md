# Advanced Usage

These patterns use only flags and behaviors verified against `gi` 1.0.1.

## Temporary output, then review

```bash
gi main python,rust -o /tmp/gi-python-rust.gitignore --force
git diff --no-index -- /dev/null /tmp/gi-python-rust.gitignore
```

Copy the file into the repository only after you accept the generated rules, including any lockfile ignores from upstream templates.

## Append without dropping local rules

```bash
gi main rust --append --force
```

`--append` keeps the existing file and adds generated sections. A review file that contained `# keep me` and `custom.local` still started with those two lines after appending Rust.

## Refresh the index

```bash
gi main python --update-index -o /tmp/gi-python.gitignore --force
```

## Auto-detect

```bash
gi main -o /tmp/gi-autodetect.gitignore --force
```

On the review Mac this detected `macOS`, `Node`, and `Python`. Detection looks at the operating system, a working `python` interpreter, and whether `node` and `npm` both run. It is a convenience, not a substitute for naming the templates you actually need.

To require an explicit list:

```bash
gi main --no-auto-detect
```

That command exits with an error when no templates are given.

## Alternate raw base URL

```bash
gi main python --from https://raw.githubusercontent.com/github/gitignore/HEAD -o /tmp/gi-python.gitignore --force
```

`--from` must serve files at the resolved template path, for example `Python.gitignore` or `Global/JetBrains.gitignore`.

## What is not available

There is no config file, alias file, custom template directory, `--dry-run`, or `gi cache` subcommand. Project-specific ignore rules belong in the generated file after you review it, or in a second ignore file that your tools already honor.

See [Configuration](configuration.md) for cache and offline limits.
