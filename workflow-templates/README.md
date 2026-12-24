# Starter workflows

Choose Virexon Python CI in Actions → New workflow, or copy python-ci.yml into .github/workflows/ci.yml. Requires pyproject.toml, uv.lock and dev dependencies Ruff and pytest. Adapt lint/test commands for other languages; retain secret scanning. Review and pin action SHAs and container digest before adoption. This is a starter, not automatic enforcement across the organization. Verify on a real product PR before requiring checks. Ensure default labels bug, enhancement and question exist in each adopting repository.
