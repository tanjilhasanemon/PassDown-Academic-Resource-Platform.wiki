# Documentation Tool 1 : Sphinx (Python Backend)
**Author:** Md Jawad Abdullah (MJA) - 2230325

## 1. Introduction
**Sphinx** is Python's standard documentation generator. In PassDown, Sphinx parses our Google-style docstrings across `routers/`, `services/`, `repositories/`, `models/`, and `schemas/` using `sphinx.ext.autodoc` and `sphinx.ext.napoleon` to build a searchable HTML reference manual.

## 2. Installation
```bash
pip install sphinx sphinx-rtd-theme
```

## 3. Configuration (`docs/source/conf.py`)
```python
import os
import sys
sys.path.insert(0, os.path.abspath('../../backend'))

extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.napoleon',
    'sphinx.ext.viewcode',
]
html_theme = 'sphinx_rtd_theme'
```

## 4. Generating HTML Documentation
```bash
cd docs
make html
```
