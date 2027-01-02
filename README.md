# gi - .gitignore Combiner

[![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-blue.svg)](https://www.python.org/downloads/)
[![Tests](https://github.com/sempervent/gi/workflows/CI/badge.svg)](https://github.com/sempervent/gi/actions/workflows/ci.yml)
[![Build](https://github.com/sempervent/gi/workflows/Build%20Cross-Platform%20Executables/badge.svg)](https://github.com/sempervent/gi/actions/workflows/build.yml)
[![Coverage](https://codecov.io/gh/sempervent/gi/branch/main/graph/badge.svg)](https://codecov.io/gh/sempervent/gi)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
A CLI tool that fetches and combines official `.gitignore` templates from [github/gitignore](https://github.com/github/gitignore) into a single, deduplicated `.gitignore` file.

The command is `gi`. The distribution name in this repository is `python-gitignore`. Do not run `pip install gi`: that PyPI project is unrelated. On 1 January 2027, `python-gitignore` was not published on PyPI. Install from source or from a [GitHub Release](https://github.com/sempervent/gi/releases).

## Features

- 🚀 **Fast**: Caches templates locally for offline use
- 🧠 **Smart**: Deduplicates rules across templates while preserving comments
- 🔍 **Searchable**: List and search through 200+ available templates
- 🎯 **Flexible**: Support for aliases, case-insensitive names, and custom output paths
- 💪 **Robust**: Graceful fallback to cached content when offline
- 🖥️ **Cross-platform**: Works on macOS, Linux, and Windows

## Quick Start

### Installation

**From source:**
```bash
git clone https://github.com/sempervent/gi.git
cd gi
python -m pip install .
gi --help
```

### Basic Usage

```bash
# Combine templates into a temporary file, then review
gi main python,rust -o /tmp/gi-python-rust.gitignore --force

# List available templates
gi list

# Search for templates
gi search studio

# Show a specific template
gi show Python
gi show JetBrains

# Append to existing .gitignore
gi main python --append --force

# Custom output path
gi main python --output path/to/.gitignore --force
```

`gi main` takes one templates argument. Use commas or quotes. `gi python rust` is not a valid command.

## Commands

### `gi main <templates>`

Combine one or more `.gitignore` templates into a single file.

**Options:**
- `-o, --output PATH`: Output file path (default: `.gitignore`)
- `-a, --append`: Append to existing `.gitignore` instead of replacing
- `-f, --force`: Overwrite existing file without prompting
- `--no-cache`: Ignore cache for this run
- `--update-index`: Refresh the list of available templates
- `--from URL`: Override source repository URL (advanced)

**Examples:**
```bash
# Basic usage
gi main python,scala,rust -o /tmp/gi-python-scala-rust.gitignore --force

# With options
gi main python --append --force
gi main cpp,java --output .gitignore --force
gi main "python scala rust" --force
```

### `gi list`

List all available `.gitignore` templates.

```bash
gi list
```

### `gi search <query>`

Search for templates by name (case-insensitive).

```bash
gi search python
gi search studio
gi search global
```

### `gi show <template>`

Display the raw content of a specific template.

```bash
gi show Python
gi show Global/JetBrains
```

### `gi doctor`

Show diagnostic information about gi's cache and configuration.

```bash
gi doctor
```

## Template Aliases

gi supports convenient aliases for common templates:

| Alias | Maps to |
|-------|---------|
| `cpp` | `C++` |
| `csharp`, `c#` | `VisualStudio` |
| `vscode` | `Global/VisualStudioCode` |
| `macos`, `mac` | `macOS` |
| `jetbrains`, `intellij`, `idea` | `Global/JetBrains` |
| `vim` | `Global/Vim` |
| `emacs` | `Global/Emacs` |
| `sublime` | `Global/SublimeText` |
| `atom` | `Global/Atom` |
| `eclipse` | `Global/Eclipse` |
| `netbeans` | `Global/NetBeans` |
| `xcode` | `Global/Xcode` |
| `android` | `Global/Android` |
| `ios` | `Global/iOS` |
| `windows` | `Windows` |
| `linux` | `Linux` |
| `node`, `npm`, `yarn`, `js`, `javascript` | `Node` |
| `ts`, `typescript` | `TypeScript` |
| `react` | `React` |
| `vue` | `Vue` |
| `angular` | `Angular` |
| `svelte` | `Svelte` |
| `next` | `Next.js` |
| `nuxt` | `Nuxt.js` |
| `gatsby` | `Gatsby` |
| `django` | `Django` |
| `flask` | `Flask` |
| `fastapi` | `FastAPI` |
| `rails` | `Rails` |
| `spring` | `Spring` |
| `gradle` | `Gradle` |
| `maven` | `Maven` |
| `sbt`, `scala` | `Scala` |
| `kotlin` | `Kotlin` |
| `java` | `Java` |
| `go`, `golang` | `Go` |
| `rust` | `Rust` |
| `c` | `C` |
| `c++`, `cxx` | `C++` |
| `fsharp` | `FSharp` |
| `vb`, `vbnet` | `VisualBasic` |
| `php` | `PHP` |
| `ruby` | `Ruby` |
| `perl` | `Perl` |
| `python`, `py` | `Python` |
| `r` | `R` |
| `matlab` | `MATLAB` |
| `octave` | `Octave` |
| `julia` | `Julia` |
| `haskell` | `Haskell` |
| `ocaml` | `OCaml` |
| `erlang` | `Erlang` |
| `elixir` | `Elixir` |
| `clojure` | `Clojure` |
| `lisp` | `CommonLisp` |
| `scheme` | `Scheme` |
| `racket` | `Racket` |
| `lua` | `Lua` |
| `tcl` | `Tcl` |
| `awk` | `Awk` |
| `bash` | `Bash` |
| `zsh` | `Zsh` |
| `fish` | `Fish` |
| `powershell`, `ps1` | `PowerShell` |
| `docker` | `Docker` |
| `kubernetes`, `k8s` | `Kubernetes` |
| `terraform` | `Terraform` |
| `ansible` | `Ansible` |
| `vagrant` | `Vagrant` |
| `packer` | `Packer` |
| `helm` | `Helm` |

## Caching

gi caches templates locally for fast, offline access:

- **macOS** (verified): `~/Library/Caches/gi/`
- **Linux** (typical `platformdirs` path): `~/.cache/gi/`
- Confirm with `gi doctor`

The cache includes:
- Template index (refreshed every 24 hours)
- Individual template files
- Metadata for efficient updates

## Output Format

Generated `.gitignore` files include:

1. **Header** with generation info and source templates
2. **Section markers** for each template
3. **Deduplicated content** (preserves first occurrence)
4. **Clean formatting** with collapsed blank lines

Example output:
```gitignore
# .gitignore generated by gi
# Source: github/gitignore (HEAD) — fetched 2024-01-15 10:30:00 UTC
# Templates: Python, Rust

###> Python.gitignore
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# C extensions
*.so
###< Python.gitignore

###> Rust.gitignore
# Generated by Cargo
debug/
target/

Cargo.lock
###< Rust.gitignore
```

## Offline Mode

gi works offline using cached templates. If you're offline and need to refresh the template list:

```bash
# This will fail gracefully and show cached templates
gi list

# When back online, refresh the index
gi main python --update-index --force
```

## Windows Notes

On Windows, confirm the cache path with `gi doctor`. If you encounter permission issues, check that the cache directory is writable.

## Development

### Quick Setup

```bash
git clone https://github.com/sempervent/gi.git
cd gi
bash scripts/install.sh  # Automated setup
```

### Automation Scripts

We provide several automation scripts to streamline development:

| Script | Purpose | Usage |
|--------|---------|-------|
| `scripts/install.sh` | Automated installation | `bash scripts/install.sh` |
| `scripts/bump_version.py` | Version management | `python scripts/bump_version.py minor` |
| `scripts/build.py` | Cross-platform builds | `python scripts/build.py` |
| `scripts/build-local.sh` | Quick local builds | `bash scripts/build-local.sh` |
| `scripts/release.py` | Release management | `python scripts/release.py tag` |

**Examples:**
```bash
# Bump version (0.2.0 → 0.3.0)
python scripts/bump_version.py minor

# Build executable locally
bash scripts/build-local.sh

# Create release tag
python scripts/release.py tag
```

For detailed documentation, see [Scripts Documentation](docs/developer-guide/scripts.md).

### Manual Setup

```bash
git clone https://github.com/sempervent/gi.git
cd gi
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

### Running Tests

```bash
pytest tests/ -v
```

### Code Quality

```bash
# Format code
ruff format gi/ tests/

# Lint code
ruff check gi/ tests/
```

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Acknowledgments

- Templates sourced from [github/gitignore](https://github.com/github/gitignore)
- Built with [Typer](https://typer.tiangolo.com/) and [Rich](https://rich.readthedocs.io/)