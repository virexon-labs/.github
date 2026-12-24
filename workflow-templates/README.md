# Starter workflows

Choose Virexon Python CI in Actions → New workflow, or copy python-ci.yml into .github/workflows/ci.yml. Requires pyproject.toml, uv.lock and dev dependencies Ruff and pytest. Adapt lint/test commands for other languages; retain secret scanning. Review and pin action SHAs and container digest before adoption. This is a starter, not automatic enforcement across the organization. Verify on a real product PR before requiring checks. Ensure default labels bug, enhancement and question exist in each adopting repository.

When copying manually, replace `$default-branch` with the target default branch. uv is pinned to 0.7.22 as a reproducible baseline; compatibility must be tested. Action and scanner tags are retained because upstream immutable SHAs/digests have not been independently verified; do not invent pins. Verify and pin before production adoption.
