# Best Practices

## Name templates that exist

```bash
gi search python
gi main python,rust -o /tmp/gi-python-rust.gitignore --force
```

Do not assume framework names from blog posts. Search first.

## Keep only the templates you need

Each extra template adds rules. A Python repository does not need a Rust section unless the tree actually contains Rust.

## Put the more specific template first when overlap matters

Deduplication keeps the first copy of a repeated rule. If two templates share a pattern and the surrounding comments differ, order decides which comment block survives.

```bash
gi main rust,python -o /tmp/gi-rust-python.gitignore --force
```

## Review generated files

Upstream templates can ignore lockfiles or IDE folders you meant to commit. Write to a temporary path, then diff.

## Do not commit until you have read Cargo.lock and similar rules

The Rust template includes `Cargo.lock` with a comment about libraries versus executables. Edit the generated file if your project needs a different choice.

## Cache is not a full offline mode

Python and Rust reused the cache offline. `VisualStudioCode` did not. Run `gi doctor` if a later offline combine fails.

## Install the right package

Use a clone of [sempervent/gi](https://github.com/sempervent/gi) or a GitHub Release binary. Do not `pip install gi`.
