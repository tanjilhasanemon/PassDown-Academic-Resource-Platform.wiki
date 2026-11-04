# Continuous Integration (CI) using GitHub Actions
**Author:** Tanjil Hasan Emon (THE) - 2331024

## Overview
PassDown uses **GitHub Actions** (`.github/workflows/ci.yml`) to automatically verify every push and Pull Request before merging into `main`:
1. **Coding Standard Verification:** Runs `ruff check .` to enforce PEP 8 and import sorting.
2. **Automated Unit & Integration Tests:** Runs `pytest --cov=app` across all functional requirements and role/permission matrix boundaries (`401`/`403`/`404`/`409`).
