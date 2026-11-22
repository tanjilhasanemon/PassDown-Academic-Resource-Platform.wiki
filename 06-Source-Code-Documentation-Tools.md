# PassDown
## Source Code Documentation Tools (Sphinx, TypeDoc & OpenAPI)

| Document field | Value |
|---|---|
| Document version | 2.0 â€” Final Production Documentation Standard |
| Course | CSE 451 â€” Software Engineering |
| Institution | Independent University, Bangladesh (IUB) |
| Project | PassDown â€” Academic Resource-Sharing Platform |
| Authors | Md Jawad Abdullah (`MJA`, ID: `2230325`) & S M Mashraful Islam (`SMMI`, ID: `2230836`) |
| Tools Covered | **Sphinx** (`autodoc` + `napoleon` + `sphinx_rtd_theme`), **TypeDoc** (TSDoc/JSDoc), **FastAPI OpenAPI / Swagger UI** |
| Docstring Coverage | `349 / 349` (`100.0%`) backend modules, classes, and functions â€” enforced in CI |

---

## 1. Purpose & Tool Selection Rationale

Manual external documentation quickly falls out of sync with evolving codebases. PassDown eliminates documentation drift by treating **source code as the single source of truth**: every backend Python module, class, and function is documented with **Google-style docstrings** parsed by **Sphinx**, every frontend TypeScript interface and API helper is documented with **TSDoc/JSDoc** parsed by **TypeDoc**, and every REST endpoint is self-documented via **FastAPI OpenAPI 3.1 (`/api/docs`)**.

### Comparison of Source Code Documentation Tools

| Ecosystem | Tool | Pros | Cons | Decision |
|---|---|---|---|---|
| **Python Backend** | **Sphinx (`autodoc` + `napoleon`)** | â€¢ Industry standard for Python; parses Google-style docstrings & Python 3.11+ type hints.<br>â€¢ Supports ECB layer organization (`.rst`), full-text search, and source-code links (`viewcode`).<br>â€¢ Builds cleanly inside GitHub Actions CI. | â€¢ Initial `conf.py` and `.rst` setup takes slightly more effort than minimal tools. | **Selected** |
| **Python Backend** | `pdoc` | â€¢ Zero-config HTML generation. | â€¢ Less customizable sectioning and weaker multi-layer architectural structuring. | Not selected |
| **TypeScript Frontend** | **TypeDoc (TSDoc/JSDoc)** | â€¢ Natively parses `tsconfig.json` and TypeScript interfaces without duplicating types in `@param {type}` tags.<br>â€¢ Generates clean, searchable static HTML docs via `npm run docs`. | â€¢ Requires clean strict TypeScript compilation (`tsc`) to avoid type warnings. | **Selected** |
| **TypeScript Frontend** | Plain `JSDoc` | â€¢ Widely known in legacy JavaScript projects. | â€¢ Poor support for modern TypeScript generics, unions, and React 19 TSX syntax. | Not selected |
| **REST Contract** | **FastAPI OpenAPI / Swagger UI** | â€¢ Zero-drift interactive API testing directly at `/api/docs` and `/api/redoc` on live Vercel. | â€¢ Documents HTTP boundary only (does not document internal Control/Entity classes). | **Selected (Companion)** |

---

## 2. Tool 1: Sphinx (Python / FastAPI Backend)

### 2.1 Installation & Dependencies
Sphinx and the Read the Docs HTML theme are pinned in `backend/requirements-dev.txt`:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --only-binary=:all: -r requirements-dev.txt
```

Installed documentation packages:
* `sphinx>=7.4.7` â€” Core documentation generator.
* `sphinx-rtd-theme>=2.0.0` â€” Responsive Read the Docs HTML theme.

### 2.2 Configuration (`docs/source/conf.py`)
`docs/source/conf.py` adds `../../backend` to `sys.path` and enables three core extensions:
* `sphinx.ext.autodoc` â€” Imports PassDown modules and extracts docstrings & signatures automatically.
* `sphinx.ext.napoleon` â€” Translates human-readable Google-style docstrings (`Args:`, `Returns:`, `Raises:`) into reStructuredText.
* `sphinx.ext.viewcode` â€” Adds `[source]` links next to every documented class and function.

```python
"""Sphinx Configuration for PassDown Source Code Documentation."""

import os
import sys

sys.path.insert(0, os.path.abspath("../../backend"))

project = "PassDown â€” Academic Resource-Sharing Platform"
copyright = "2026, PassDown Engineering (IUB CSE 451)"
author = "Tanjil Hasan Emon & PassDown Team"
release = "1.0.0"

extensions = [
    "sphinx.ext.autodoc",
    "sphinx.ext.napoleon",
    "sphinx.ext.viewcode",
]

napoleon_google_docstring = True
napoleon_numpy_docstring = False
napoleon_include_init_with_doc = True

autodoc_member_order = "bysource"
autodoc_typehints = "description"

templates_path = ["_templates"]
exclude_patterns: list[str] = []

html_theme = "sphinx_rtd_theme"
html_static_path = ["_static"]
```

### 2.3 ECB-Aligned Documentation Structure (`docs/source/`)
Our `.rst` files mirror PassDown's **Entityâ€“Controlâ€“Boundary (ECB)** architecture so evaluators can browse documentation by architectural layer:

| File | Documented PassDown Modules |
|---|---|
| `docs/source/index.rst` | Master Table of Contents (`toctree`), General Index, Module Index, and Search page. |
| `docs/source/entity_layer.rst` | `models.app_user`, `models.course`, `models.core_material`, `models.contribution`, `models.request`, `models.study_group`, `models.user_session`, `models.audit_log`, and all `repositories.*`. |
| `docs/source/control_layer.rst` | `services.auth`, `services.user`, `services.course`, `services.core_material`, `services.contribution`, `services.request`, `services.session`, `services.stats`, `core.security`, `core.rbac`, `core.config`. |
| `docs/source/boundary_layer.rst` | All `api.v1.*` FastAPI routers (`auth`, `me`, `courses`, `core_materials`, `contributions`, `requests`, `groups`, `admin`, `admin_ops`) and all Pydantic `schemas.*`. |

### 2.4 Google-Style Docstring Conventions (Good vs. Bad Practice)

```python
# Good Practice â€” Clear summary, Args, Returns, Raises & Python 3.11+ type annotations
def validate_http_url(value: str) -> str:
    """Validate that an external academic resource URL uses http or https.

    Args:
        value: Raw external resource URL submitted via API schema.

    Returns:
        Trimmed URL string verified to have a valid scheme and network location.

    Raises:
        ValueError: If the URL is blank, exceeds 2048 characters, or uses a
            disallowed scheme such as ``javascript:`` or ``data:``.
    """
    cleaned = value.strip()
    if not cleaned:
        raise ValueError("URL cannot be empty")
    if len(cleaned) > 2048:
        raise ValueError("URL must be at most 2048 characters")
    parsed = urlparse(cleaned)
    if parsed.scheme not in ("http", "https") or not parsed.netloc:
        raise ValueError("URL must be a valid http or https link")
    return cleaned

# Bad Practice â€” Missing docstring, no parameter/return documentation, no types
def validate_http_url(value):
    # validates url
    return value.strip()
```

### 2.5 Automated 100.0% Docstring Coverage Gate
PassDown includes an automated AST test (`backend/tests/test_docstring_coverage.py`) that parses every `.py` file across `api/`, `core/`, `dependencies/`, `models/`, `repositories/`, `schemas/`, `services/`, and `main.py` and fails CI if even **one** module, class, or function lacks a docstring:

* **Verified Result:** `349 / 349` (`100.0%`) backend code items documented.

### 2.6 Generating & Viewing Sphinx HTML Documentation
```powershell
cd backend
sphinx-build -b html ../docs/source ../docs/build/html
# Open docs/build/html/index.html in any browser
```
This exact command also runs automatically in GitHub Actions (`.github/workflows/ci.yml` â†’ `Build Sphinx HTML Source Code Documentation`) on every push.

[6.1_sphinx_index.png]
![Figure 6.1](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/6.1_sphinx_index.png)

> **Figure 6.1:** *Sphinx generated HTML index showing Entity, Control, and Boundary layers.*

![Figure 6.2](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/6.2_sphinx_module.png)

> **[INSERT SCREENSHOT 6.2: Sphinx generated module page showing auto-extracted Google-style docstrings, parameter types, and `[source]` links]**

---

## 3. Tool 2: TypeDoc & TSDoc/JSDoc (React 19 / TypeScript Frontend)

### 3.1 Configuration (`frontend/typedoc.json`)
PassDown configures TypeDoc in `frontend/typedoc.json` to scan all exported TypeScript modules, interfaces, hooks, and React components under `frontend/src/`:

```json
{
  "entryPoints": ["src"],
  "entryPointStrategy": "expand",
  "out": "../docs/frontend-docs",
  "tsconfig": "tsconfig.json",
  "excludePrivate": true,
  "excludeInternal": true,
  "readme": "none"
}
```

### 3.2 TSDoc / JSDoc Conventions (Good vs. Bad Practice)
Unlike legacy JavaScript JSDoc, TypeScript already declares types in signatures, so TSDoc comments focus on **intent, parameter behavior, return semantics, and error conditions** without redundant `{type}` clutter:

```tsx
// Good Practice â€” Concise TSDoc comment paired with strict TypeScript types
/**
 * Fetches paginated public courses from `/api/v1/courses` with optional search.
 *
 * @param q - Optional case-insensitive course code or title filter (e.g., `"CSE451"`).
 * @param limit - Maximum number of records per page (1â€“100, default `50`).
 * @returns Promise resolving to a paginated list of `CourseRead` items.
 */
export async function listCourses(
  q?: string,
  limit = 50,
): Promise<PaginatedResponse<CourseRead>> {
  const { data } = await apiClient.get<PaginatedResponse<CourseRead>>("/courses", {
    params: { q: q || undefined, limit },
  });
  return data;
}

// Bad Practice â€” Unstructured comment, untyped parameters, unclear return contract
// gets courses
export async function listCourses(q: any, limit: any) {
  return apiClient.get("/courses");
}
```

### 3.3 Generating & Viewing TypeDoc HTML Documentation
```powershell
cd frontend
npm run docs
# Runs: npx --yes typedoc --options typedoc.json
# Output: docs/frontend-docs/index.html
```

[6.3_typedoc_index.png]
![Figure 6.3](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/6.3_typedoc_index.png)

> **Figure 6.3:** *TypeDoc generated HTML documentation for the React/TypeScript frontend.*

---

## 4. Tool 3: Live OpenAPI 3.1 & Swagger UI (`/api/docs`)

In addition to offline Sphinx and TypeDoc HTML manuals, FastAPI automatically compiles PassDown's router decorators, Pydantic v2 schemas, `Query(..., description=...)` annotations, and OAuth2 scopes into a live **OpenAPI 3.1** specification accessible on the deployed Vercel URL:

* **Interactive Swagger UI:** `https://<your-vercel-url>/api/docs` (supports live `Authorize` Bearer token testing across all `/api/v1/*` endpoints).
* **ReDoc Reference View:** `https://<your-vercel-url>/api/redoc`
* **Raw OpenAPI JSON Schema:** `https://<your-vercel-url>/api/openapi.json`

[6.4_swagger_api_docs.png]
![Figure 6.4](https://raw.githubusercontent.com/wiki/tanjilhasanemon/PassDown-Academic-Resource-Platform/6.4_swagger_api_docs.png)

> **Figure 6.4:** *Live FastAPI OpenAPI Swagger UI (/api/docs) on Vercel.*

---

## 5. Documentation Verification Summary

| Documentation Layer | Tool | Source Location | Build Command | Output Location | Automated Check |
|---|---|---|---|---|---|
| **Backend Source Docs** | Sphinx (`autodoc` + `napoleon`) | `backend/` + `docs/source/` | `sphinx-build -b html ../docs/source ../docs/build/html` | `docs/build/html/index.html` | GitHub Actions CI + `test_docstring_coverage.py` (`100.0%`) |
| **Frontend Source Docs** | TypeDoc (TSDoc) | `frontend/src/` + `frontend/typedoc.json` | `npm run docs` | `docs/frontend-docs/index.html` | Strict `tsc --noEmit` in CI |
| **REST API Contract** | FastAPI OpenAPI 3.1 | `backend/api/v1/` + `backend/schemas/` | Auto-generated at runtime | `/api/docs` & `/api/redoc` | Verified via `TestClient` integration tests |

---

## 6. References
1. Sphinx Official Documentation (`autodoc` & `napoleon`): https://www.sphinx-doc.org/en/master/
2. Read the Docs Sphinx Theme: https://sphinx-rtd-theme.readthedocs.io/
3. Google Python Style Guide â€” Docstrings: https://www.google.com/search?q=https://google.github.io/styleguide/pyguide.html%2338-comments-and-docstrings
4. TypeDoc Official Documentation: https://typedoc.org/
5. TSDoc Standard Specification: https://tsdoc.org/
6. FastAPI OpenAPI & Interactive Docs: https://www.google.com/search?q=https://fastapi.tiangolo.com/features/%23automatic-docs

---
