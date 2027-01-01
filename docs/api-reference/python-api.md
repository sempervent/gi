# Python API

The installable package is imported as `gi`. The public CLI entry point is `gi.__main__:main`. The helpers below exist in 1.0.1. Names such as `TemplateFetcher`, `TemplateCombiner`, and `gi.exceptions` do not.

## Fetch

```python
from gi.fetch import GitIgnoreFetcher

fetcher = GitIgnoreFetcher()
index = fetcher.get_index()
python = fetcher.get_template("Python")
matches = fetcher.search_templates("python")
names = fetcher.list_templates()
info = fetcher.get_template_info("Python")
```

`get_template_info` returns the index record (`name`, `path`, `download_url`, `size`) or `None`. Templates have no description field.

`get_index()` and `get_template()` raise `RuntimeError` when the network request fails and no cache is available.

## Combine

```python
from gi.combine import combine_templates

text = combine_templates({
    "Python": "__pycache__/\n",
    "Node": "node_modules/\n",
})
```

Dictionary key order is the section order. For the repository fixtures, pass the contents of `tests/fixtures/Python.gitignore` and `tests/fixtures/Rust.gitignore`. The CLI path for that pair is on [Quick Start](../getting-started/quick-start.md).

Related functions in `gi.combine`: `parse_lines`, `normalize_line`, `deduplicate_lines`, `generate_header`, `merge_with_existing`, `collapse_blank_lines`.

## Names

```python
from gi.names import normalize_template_name, parse_template_names, resolve_template_names

assert parse_template_names("python,rust") == ["python", "rust"]
assert resolve_template_names(["python", "rust"]) == ["Python", "Rust"]
assert normalize_template_name("csharp") == "VisualStudio"
```

`gi.names` has `resolve_template_names` (plural). There is no `resolve_template_name`.

## Files and cache

```python
from pathlib import Path
from gi.util import get_cache_dir, read_existing_gitignore, safe_write_file

print(get_cache_dir())
existing = read_existing_gitignore(Path(".gitignore"))
safe_write_file(Path("/tmp/gi-python-rust.gitignore"), "# example\n", force=True)
```

There is no `read_gitignore` or `write_gitignore` helper.

## CLI versus library

`gi show` does not apply aliases. The combine command does, through `resolve_template_names`. If you call `GitIgnoreFetcher.get_template` yourself, pass a name the fetcher can resolve, such as `Python` or `Global/JetBrains`.
