# Orbit Vector: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Before publishing a release, verify the exact source revision, public contract, and artifacts:

- Require hosted Python 3.11–3.14 CI, dependency audit, and wheel/source builds on the candidate
  commit. Inspect the distributions for typed public modules, license, metadata, and an accurate
  `Requires-Python` range.
- Preserve contract coverage for finite, non-empty and maximum-dimension embeddings, scalar
  metadata bounds/immutability, record identifiers, query limits, and similarity-versus-distance
  score labeling. Check validation happens before provider calls in any adapter implementing the
  contract.
- Review public API names, docstrings, and the alpha stability statement together. Changes to score
  meaning, metadata types, dimension limits, identifiers, or method signatures are compatibility
  changes for every provider adapter.
- Confirm the package remains provider-neutral: model generation, vendor SDKs, filters, index
  lifecycle, and adapter-specific score normalization must not be implied as shared behavior.
- When provider adapters are introduced, add a per-adapter conformance matrix for dimensions,
  metric compatibility, metadata limits, ranking interpretation, error mapping, and lifecycle. The
  shared tests alone cannot certify a vendor backend.
- Align README, architecture, changelog, package metadata, and release notes with the same contract
  revision. Do not claim provider behavior while no provider adapter has been validated.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
