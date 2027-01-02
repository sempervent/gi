# Basic Usage Tutorial

This tutorial uses template names that existed in the github/gitignore index on 1 January 2027. Confirm others with `gi search` before you rely on them.

## Combine language templates

```bash
gi main python -o /tmp/gi-python.gitignore --force
gi main python,node -o /tmp/gi-python-node.gitignore --force
gi main python,rust -o /tmp/gi-python-rust.gitignore --force
```

Read each temporary file before copying it into a project.

## Add an editor template

```bash
gi search studio
gi main python,vscode -o /tmp/gi-python-vscode.gitignore --force
```

`vscode` is an alias on `gi main`. `gi show vscode` fails; use `gi show VisualStudioCode` to preview that template.

## Preview first

```bash
gi show Python
gi show Rust
gi show Node
```

## Append to a file that already has local rules

```bash
printf '%s\n' '# local' 'secrets.env' > /tmp/existing.gitignore
gi main rust --append --force -o /tmp/existing.gitignore
```

The local lines remain at the top of the file.

## Names that failed in review

`gi search` found no matches for `django`, `flask`, `react`, or `jupyter`. Older stacks that combined those names need a new `gi search` before they will run.

Next: [Best Practices](best-practices.md) and [Commands](../user-guide/commands.md).
