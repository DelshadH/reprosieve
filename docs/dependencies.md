# Dependency review

Review date: 2026-08-20.

The ReproSieve core has no runtime dependencies. It uses Python's standard library
for archives, hashing, subprocesses, replay, reduction, validation, and export.

The optional `openai` extra installs `openai-agents>=0.18.3,<0.20`. Version
0.19.4 is the reviewed ceiling, requires Python 3.10 or newer, and is MIT
licensed. Its signed upstream release commit is
`92aa1b905306d7f5a130d911061c44cddeaa6e20`. ReproSieve imports the SDK only
from capture bootstrap and adapter code. CI exercises the 0.18.3 floor and
0.19.4 ceiling against the public tracing interface.

Development dependencies are exact-pinned in `pyproject.toml`:

- Hatchling and Build for PEP 517 packages;
- Pytest, pytest-cov, and Hypothesis for tests;
- Ruff and mypy for static checks;
- pip-audit for vulnerability data;
- Bandit for high-severity source findings;
- detect-secrets with an audited false-positive baseline; CI checks all repository
  files through `detect-secrets-hook` and fails on findings absent from that baseline;
- pip-licenses for the transitive license inventory;
- openai-agents 0.19.4 for the real public-processor fixture, with a separate
  minimum-version job for 0.18.3;
- Hypothesis 6.163.0 for reducer differential tests.

Publishing actions remain full-SHA pinned. The 2026-08-20 review accepted
`actions/attest` 4.2.1 at
`508db95dd578ae2727ebd6217d5ba78e4fbda05d` and
`pypa/gh-action-pypi-publish` 1.14.2 at
`dc37677b2e1c63e2034f94d8a5b11f265b73ba33`; both upstream commits have valid
GitHub signature verification. The publish action update contains dependency
and Twine 7 support changes and does not change ReproSieve's OIDC-only job
boundary.

The release environment runs:

```bash
python -m pip_audit --strict --requirement requirements-audit.txt
python -m bandit -q -r src -lll
python scripts/security_check.py
pip-licenses --format=markdown --with-urls
```

No package performs an install-time project hook; installation uses standard
wheel metadata. The wheel smoke test installs ReproSieve with `--no-deps`, proving
the core command can start without the optional SDK dependency.
