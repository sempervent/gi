# Installation

`gi` is the command name. The distribution name declared in this repository is `python-gitignore`. Those names are easy to confuse with other packages, so install from this repository or from a GitHub Release unless you have independently confirmed a matching PyPI project.

## Do not install the PyPI project named gi

On 1 January 2027:

- `https://pypi.org/project/gi/` was **ginext**, a GObject-introspection package, not this CLI.
- `https://pypi.org/project/python-gitignore/` returned **404**.

Commands such as `pip install gi` and `pipx install gi` therefore install the wrong software or fail for this tool.

## Requirements

- Python 3.10 or later for a source install
- Network access on first use, unless the needed templates are already cached

## From source

```bash
git clone https://github.com/sempervent/gi.git
cd gi
python -m pip install .
gi --help
```

For development:

```bash
python -m pip install -e ".[dev]"
gi --help
python -m pytest tests/ -v
```

`gi --help` lists the real subcommands: `main`, `list`, `search`, `show`, and `doctor`. This CLI does not implement `--version`.

## From a GitHub Release

The latest release at review was [v1.0.0](https://github.com/sempervent/gi/releases/tag/v1.0.0). That release published:

- `gi-1.0.0-linux-x86_64.tar.gz`
- `gi-1.0.0-macos-x86_64.tar.gz`
- `gi-1.0.0-macos-arm64.tar.gz`
- `gi-1.0.0-windows-x86_64.zip`
- `gi-1.0.0-checksums.txt`

The source tree is version 1.0.1. Prefer the clone when you need the current CLI.

Example for macOS Apple Silicon, after downloading the archive from the release page:

```bash
tar -xzf gi-1.0.0-macos-arm64.tar.gz
chmod +x gi
./gi --help
```

## Confirm the command

```bash
gi --help
gi list
```

A successful first `gi list` on 1 January 2027 reported **240** templates and created a cache. Continue with [Quick Start](quick-start.md) or [First Steps](first-steps.md).
