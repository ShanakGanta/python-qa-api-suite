# Python QA & API Test Automation Suite

[https://github.com/ShanakGanta/python-qa-api-suite/actions/workflows/ci.yml/badge.svg]

Automated unit and REST API testing suite built with **Python 3.13**, **`pytest`**, **`requests`**, and **GitHub Actions CI**.

## Structure
- `tests/` — Automated smoke, unit, and REST API assertions
- `requirements.txt` — Pinned minimal dependencies
- `.github/workflows/ci.yml` — Headless CI execution on every push/PR

## Run Locally
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -v
cat << 'EOF' > .github/workflows/ci.yml
name: Python Pytest CI
on: [push, pull_request]
jobs:
test:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v4
- uses: actions/setup-python@v5
with:
python-version: "3.13"
- run: pip install -r requirements.txt
- run: pytest -v
