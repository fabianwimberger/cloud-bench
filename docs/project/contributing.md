---
icon: lucide/git-pull-request
---

# Contributing

The repository files are authoritative:
[CONTRIBUTING.md](https://github.com/fabianwimberger/cloud-bench/blob/main/CONTRIBUTING.md)
covers issues, branches, commit conventions and licensing.

## Local checks

```bash
uv sync --extra dev
make all
.venv/bin/mypy scripts/ --ignore-missing-imports
```

For frontend changes:

```bash
cd frontend
npm ci
npm run build
```

## Documentation site

The site is built with Zensical from `docs/` and configured in `zensical.toml`.
For documentation changes, build it with strict warnings as errors:

```bash
uvx --from zensical==0.1.8 zensical build --clean --strict
```

The [Documentation workflow](https://github.com/fabianwimberger/cloud-bench/blob/main/.github/workflows/docs.yml)
builds the dashboard and documentation together for GitHub Pages. The
documentation is served under `/docs/` alongside the dashboard at `/`.
