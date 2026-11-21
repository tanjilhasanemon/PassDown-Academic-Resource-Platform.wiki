# Section 6: Source Code Documentation Tools (Sphinx & TypeDoc)

**Project:** PassDown — Academic Resource-Sharing Platform  
**Authors:** Md Jawad Abdullah (`MJA`, 2230325) & S M Mashraful Islam (`SMMI`, 2230836)

## 6.1 Tool 1: Sphinx (Python Backend Documentation)
**Sphinx** automatically generates searchable HTML API documentation from our `349/349` (`100.0%`) backend Google-style docstrings using `sphinx.ext.autodoc`, `sphinx.ext.napoleon`, and `sphinx_rtd_theme`.

### Installation & Configuration (`docs/source/conf.py`)
```powershell
cd backend
python -m pip install --only-binary=:all: -r requirements-dev.txt
sphinx-build -b html ../docs/source ../docs/build/html
```

```python
import os
import sys

sys.path.insert(0, os.path.abspath("../../backend"))

project = "PassDown — Academic Resource-Sharing Platform"
extensions = [
    "sphinx.ext.autodoc",
    "sphinx.ext.napoleon",
    "sphinx.ext.viewcode",
]
napoleon_google_docstring = True
html_theme = "sphinx_rtd_theme"
```

### Documentation Architecture (`docs/source/`)
* `index.rst` — Master table of contents organized by ECB architectural layer.
* `entity_layer.rst` — Auto-documents `models.*` and `repositories.*`.
* `control_layer.rst` — Auto-documents `services.*` and `core.*`.
* `boundary_layer.rst` — Auto-documents `api.v1.*` and `schemas.*`.

> **[INSERT SCREENSHOT 6.1: Sphinx generated HTML index page (`docs/build/html/index.html`) showing Entity, Control, and Boundary layers]**

> **[INSERT SCREENSHOT 6.2: Sphinx generated module reference page showing auto-extracted docstrings and type annotations]**

## 6.2 Tool 2: TypeDoc & OpenAPI Swagger UI (Frontend & REST API)
**TypeDoc** (`frontend/typedoc.json`) parses TypeScript interfaces, API clients, and React components using TSDoc/JSDoc annotations into static HTML documentation, while FastAPI automatically serves live interactive **OpenAPI Swagger UI** at `/api/docs`.

### Configuration (`frontend/typedoc.json`) & Generation
```json
{
  "entryPoints": ["src"],
  "entryPointStrategy": "expand",
  "out": "../docs/frontend-docs",
  "tsconfig": "tsconfig.json",
  "excludePrivate": true
}
```

```powershell
cd frontend
npm run docs
```

> **[INSERT SCREENSHOT 6.3: TypeDoc generated HTML documentation (`docs/frontend-docs/index.html`) for the React/TypeScript frontend]**

> **[INSERT SCREENSHOT 6.4: Live FastAPI OpenAPI Swagger UI (`/api/docs`) showing all `/api/v1/*` endpoints]**
