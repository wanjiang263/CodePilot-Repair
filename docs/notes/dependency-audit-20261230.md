# Dependency audit remediation (2026-12-30)

Base: `a615d746f8e35100eac86c495a7ef2f4a2703baf` (main). This is a
dependency maintenance candidate; existing Phase 37 and release evidence
remains historical. No audit exceptions or workflow changes were introduced.

## Runtime Python

The [2026-12-28 dependency audit](https://github.com/wanjiang263/CodePilot-Repair/actions/runs/52289063183)
reported nine advisory records across two installed packages (duplicate aliases
account for part of that count).

| Original lock | New lock | Remediation |
| --- | --- | --- |
| opentelemetry-api 1.45.1 | 1.45.2 | Patched FastAPI transitive dependency; [GHSA-mf5v-w3w3-f6cg](https://github.com/advisories/GHSA-mf5v-w3w3-f6cg) |
| langgraph-sdk 0.4.6 | 0.4.16 | First released SDK version using meteorjson; [PyPI metadata](https://pypi.org/pypi/langgraph-sdk/0.4.16/json) |
| langsmith 0.14.4 | 0.17.0 | First released LangSmith version using meteorjson; [PyPI metadata](https://pypi.org/pypi/langsmith/0.17.0/json) |
| orjson 3.13.0 | removed | Both former transitive parents migrated |
| meteorjson (absent) | 3.13.0 | [Trail of Bits maintained replacement](https://github.com/trailofbits/meteorjson) |

PyPI metadata and [PYSEC-2026-4403](https://osv.dev/vulnerability/PYSEC-2026-4403),
[4404](https://osv.dev/vulnerability/PYSEC-2026-4404),
[4405](https://osv.dev/vulnerability/PYSEC-2026-4405) and
[4406](https://osv.dev/vulnerability/PYSEC-2026-4406) showed no patched release of
orjson 3.13.0 as of this check. The replacement is through released upstream
SDKs, not an import shim or ignored advisory. The runtime dependency floors
also apply to wheel installs without the lockfile. Existing LangGraph,
LangChain-Core and FastAPI versions are unchanged. Meteorjson is a temporary
upstream maintenance fork, with support stated through 2027-05-31; review the
upstream migration path before then rather than relying on it indefinitely.
The project's upstream security tab also lists two moderate, currently unpatched
advisories for 3.13.0 about [transient dataclass metadata retention](https://github.com/trailofbits/meteorjson/security/advisories/GHSA-qqhf-38q8-r27p)
and [timezone callback exceptions](https://github.com/trailofbits/meteorjson/security/advisories/GHSA-qrww-563p-hxwh).
These concern application-provided Python objects, are not reported by the
PyPI-backed audit, and their reachability in CodePilot was not established.
Do not infer that a clean pip-audit means this replacement is risk-free.

## Frontend

After the Python audit passed, a standalone npm audit exposed eight advisory
package entries that the prior workflow did not reach. Non-force
`npm audit fix --package-lock-only --ignore-scripts` applied compatible
fixes; no production-direct JavaScript dependency changed. Explicitly
raise Vite's floor and move the **dev-only** jsdom from 25.0.1 to 27.1.0:
parse5 7.x has no patched release in the registry, while jsdom 27.1.0 accepts
parse5 8.1.1 and retains the documented Node 22.12+/24 support. No arbitrary
transitive override or forced global upgrade was used.

| Dependency | Previous | Candidate |
| --- | --- | --- |
| cross-spawn | 7.0.6 | 7.1.2 |
| minimatch | 11.0.5 | 11.0.31 |
| vite | 6.4.5 | 6.4.6 |
| semver | 6.3.1 | 6.3.2 |
| postcss-selector-parser | 6.1.5 | 6.1.6 |
| ws | 8.22.0 | 8.23.4 |
| jsdom (dev) | 25.0.1 | 27.1.0 |
| parse5 | 7.3.0 | 8.1.1 |

Supporting transitive changes are npm's required dependency-tree changes.
The Python and frontend CycloneDX SBOMs and Python license inventory were
refreshed from the current locks, including previously stale inventory rows.
The existing release inventories/reports are not evidence that this new
candidate was released.

## Verification

Local Linux CPython 3.12.16, uv 0.13.15, Node 24.24.0, npm 11.21.3.

- `uv lock --check`, `uv sync --frozen --extra dev --python 3.12`: passed.
- Base runtime audit per `.github/workflows/dependency-audit.yml`:
  `uv export --frozen --no-dev --no-emit-project --no-hashes` followed by
  `pip-audit --no-deps --disable-pip -r requirements-audit.txt`:
  exit 0, **No known vulnerabilities found**.
- `npm audit --package-lock-only --registry=https://registry.npmjs.org`:
  exit 0, **found 0 vulnerabilities** (entire frontend lockfile).
- `npm ci --ignore-scripts`, `npm run typecheck`, `npm run lint`,
  `npm test` (14 files / 50 passed) and `npm run build`: passed. Vite
  build emitted the non-fatal chunk-size warning.
- `ruff check src tests scripts`, `ruff format --check src tests scripts`
  (556 files), `mypy src` (218 source files): passed.
- `uv build --no-sources` produced both wheel and sdist; wheel metadata
  includes all three new security floors. Actual CLI `codepilot --version`
  passed, both SDKs import, meteorjson roundtrip passed, and orjson is absent.
- `pytest -q tests/unit/graph tests/graph tests/api tests/unit/api
  tests/unit/llm/test_tracking_chain_accounting.py -m "not docker and not llm"`:
  **655 passed, 1 skipped, 13 deselected** in 247.30 s. The sole skip requires
  historical GLM14 archives absent from the clean checkout; deselections
  are the explicit Docker/LLM filter.
- No Docker or paid LLM run was performed; browser E2E and full offline
  suite are not claimed. Remote GitHub Actions were not run on this candidate.

## Residual optional-extra advisories

The CI Python export omits extras. A separate stricter audit
(`uv export --frozen --no-dev --all-extras --no-emit-project --no-hashes`
with the same pip-audit command) found **34 advisory entries** in
three optional-only packages. These remain open; this change does not
claim universal lockfile vulnerability clearance.

| Optional package | Locked version | Fix version covering all reported entries | Existing Dependabot PR |
| --- | --- | --- | --- |
| filelock (embeddings / SWE-bench) | 4.2.9 | 4.3.0 | [#37](https://github.com/wanjiang263/CodePilot-Repair/pull/37) |
| soupsieve (SWE-bench) | 2.10 | 4.0.0 | [#34](https://github.com/wanjiang263/CodePilot-Repair/pull/34) |
| transformers (embeddings) | 5.22.1 | 5.25.0 | [#39](https://github.com/wanjiang263/CodePilot-Repair/pull/39) |

These should be handled separately with dedicated optional-model and
SWE-bench Harness validation; the base installation no longer contains the
original two affected packages in vulnerable versions. Existing Dependabot
PRs are not automatically merged. Do not publish a stable/production claim
from this maintenance run.
