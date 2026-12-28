# cramp-twins-face-detection
Face detection and character recognition in The Cramp Twins cartoon.

Statement is [here](./docs/cramp-twins-statement.pdf). Report is [here](./docs/report.pdf).

## Running instructions

This project uses [uv](https://docs.astral.sh/uv/getting-started/installation/) and Python 3.14.

### Install dependencies

From the project root:

```bash
uv sync
```

This creates `.venv/` and installs the versions pinned in `uv.lock`. The direct dependencies are listed in `pyproject.toml`. To add another one, use `uv add <package>`.

### Run

```bash
uv run cramp-twins-face-detection
```

### Build the report

Needs `latexmk` (included in TeX Live and MacTeX).

```bash
make -C docs/report
```
