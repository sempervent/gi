# CI/CD Integration

CI jobs should install this project from source or from a release archive. Do not run `pip install gi`.

## Example GitHub Actions job

This job clones the repository, installs it, and writes a temporary file. It does not commit.

```yaml
name: Generate gitignore preview
on:
  workflow_dispatch:

jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          repository: sempervent/gi
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: python -m pip install .
      - run: gi main python,rust -o /tmp/gi-python-rust.gitignore --force
      - run: cat /tmp/gi-python-rust.gitignore
```

Pin a commit or release tag if the job must be reproducible. Live templates from github/gitignore can change between runs.

## Release binary

Tagged releases publish archives such as `gi-1.0.0-linux-x86_64.tar.gz`. Download and checksum those files from the [release page](https://github.com/sempervent/gi/releases) rather than assuming a PyPI package.

## Do not auto-commit generated files without review

A scheduled job that overwrites `.gitignore` can drop local rules or pick up upstream template changes. Prefer a preview artifact, then a human commit.
