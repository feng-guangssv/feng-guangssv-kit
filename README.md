# feng-guangssv-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m feng_guangssv_kit.cli --help
```

```python
from feng_guangssv_kit.core import FengGuangssvTool

tool = FengGuangssvTool()
print(tool)
```

## Layout

```
feng_guangssv_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 feng-guangssv
