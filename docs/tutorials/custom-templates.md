# Custom Templates

`gi` 1.0.1 does not load custom template files from a home directory, a project folder, or a config file. There is no command to register `MyTemplate.gitignore`.

## What you can do instead

1. Generate the official templates you need:

```bash
gi main python,rust -o /tmp/gi-python-rust.gitignore --force
```

2. Append project-specific rules to that file after review:

```gitignore
# local
.secrets/
```

3. If you maintain a separate raw collection, `--from` can change the download base URL. The template index still comes from the github/gitignore API, so names must still resolve through that index.

```bash
gi main python --from https://raw.githubusercontent.com/github/gitignore/HEAD -o /tmp/gi-python.gitignore --force
```

## Preview official templates

```bash
gi show Python
gi show Rust
```

Custom metadata headers, inheritance, and template validation scripts are outside this tool.
