# Review campaign 2026-07 — Phase 2/2 findings (`05b-avastai-arch`)

**Repo:** `christianha1111/vastai_client`  ·  **Default branch:** `main`  ·  **Date:** 2026-07-24

> **Why this file exists (read first).** The campaign asks every finding to be
> filed as a GitHub issue and every proposal verdict to be posted as an issue
> comment. **GitHub Issues are disabled on this repository** (`POST /issues` →
> `410 Issues has been disabled in this repository`, re-confirmed at the start of
> this phase), and direct REST issue/label creation is blocked by the session
> proxy. No tracking issue exists and none can be created. Per the campaign's
> documented fallback, all Phase 2 findings and the #31/#32 verdicts are written
> here. **To file them:** enable Issues (Repo → Settings → Features → Issues),
> create the five labels (see Phase 1 doc), then open one issue per finding and
> post the #31/#32 verdicts once those proposals exist as issues.

## Scope reality check (important)

Phase 2's brief assumes an **"avastai-manager" application**: `src/manager.py`, a
database layer with stored procedures, and two live proposal issues **#31**
(replace the `vastai_client` fork with the official `vastai` SDK) and **#32**
(offer-history schema + price-analysis query layer). **None of that is in this
repository.** This repo is the small pure-Python **vast.ai client library**
(`vastai_client/`, 4 modules, ~690 LOC). Concretely:

- No `src/` directory, no `manager.py`, no DB / stored-procedure / migration code.
- No `#31` / `#32` (the repo has **0 issues** and Issues are disabled).
- This repo *is*, in effect, the `vastai_client` fork that #31 proposes replacing.

Consequences for this phase, stated honestly:

- **#31** can be evaluated on its *substance* — this repo defines the fork's API
  surface, so "does the official SDK cover what the fork provides?" is
  answerable here. What is **not** verifiable here is which of those methods the
  manager actually calls (that lives in the manager repo).
- **#32** is entirely about the manager's database. There is **no** DB code here
  to verify its claims against, so a stick/amend/replace verdict on #32 cannot be
  responsibly given from this repo. One code-grounded note is provided; the rest
  must be done in a session with the manager repo.

Phase 1 (`05a-avastai-review`) already filed 14 code-level findings (F1–F14) in
`docs/review-campaign-findings-05a-avastai-review.md` (PR #2) and added
`docs/OVERVIEW.md` (PR #1). Phase 2 findings below are **AR1–AR9** and are
de-duplicated against F1–F14 (cross-references noted inline).

---

# Part 1 — Proposal verdicts

## Proposal #31 — Replace the `vastai_client` fork with the official `vastai` SDK

**Verdict: STICK (do it) — with amendments.** Replacing this fork is the right
direction; the amendments are about *migration mechanics*, not whether to migrate.

### Why replace (grounded in this repo)

Phase 1 established that the fork is materially broken/unmaintained: the runtime
dep `requests` isn't declared (F3), it fails to import on its own declared Python
floor (F4), several methods crash on ordinary inputs (F5, F6), `create_instance`
returns the wrong type and prints docker credentials to stdout (F2, F7), and it
carries a debug/`print` and Python-2 legacy. Upstream metadata still points at
`Barahlush/vastai-client` (see AR6). This is a maintenance liability.

### API surface the fork exposes (what a replacement must cover)

`VastClient` (in `vastai_client/vast_client.py`) provides: `search_offers`,
`get_instances`, `get_hosted_machines` / `show_hosted_machines`, `ssh_url` /
`scp_url` / `get_ssh_url`, `create_instance`, `start_instance`, `stop_instance`,
`reboot_instance`, `destroy_instance`, `label_instance`, `change_bid`, `execute`,
`logs`, `copy`, `set_api_key`, `reset_api_key`. Plus the query mini-language in
`vast_utils.parse_query` (operator + field-alias + unit-multiplier handling).

### Amendments to the proposal

1. **Return-shape gap is the real migration cost.** The official `vastai` package
   (`vast-ai/vast-python`, `from vastai import VastAI`) exposes equivalent
   *verbs*, but its methods are CLI-derived and return printed text / JSON
   (via a `raw=True`-style flag), **not** this fork's typed `dacite`-parsed
   dataclasses (`Machine`, `Instance`, `Contract`). The manager almost certainly
   depends on those typed objects. The migration must therefore add a thin typed
   adapter that parses the official SDK's JSON back into the manager's models —
   budget for that, don't assume a drop-in swap.
2. **Do a per-method coverage audit in the manager repo.** Before ripping the
   fork out, enumerate exactly which of the ~18 methods above `src/manager.py`
   calls, and confirm each has an official-SDK equivalent *with the arguments the
   manager passes* (e.g. `create_instance`'s `runtype`/`onstart`/`image_login`
   handling, `change_bid`, `copy` VRL parsing). Attach that mapping table to #31.
3. **Preserve the query mini-language semantics.** The manager's saved query
   strings rely on field aliases (`dph`→`dph_total`, `reliability`→`reliability2`,
   `cuda_vers`→`cuda_max_good`) and unit multipliers (`gpu_ram`/`cpu_ram` ×1000,
   `duration` days→seconds). Verify the official SDK applies the same
   normalization, or keep a shim, so existing queries don't silently change
   meaning. (Note F9 in Phase 1: the fork's aliasing is itself buggy — migrating
   is a chance to fix it, not replicate it.)
4. **Sequence it with #32.** The typed adapter from amendment 1 is the natural
   home for the "price-analysis query layer" of #32; do #31's adapter design and
   #32's schema together so field names line up (see #32 note below).

**Suggested labels for #31:** `P2-medium`, `enhancement`, `[arch]` prefix.
**Ordering:** #31 should land before or together with #32's query layer (they
share the field-name contract).

## Proposal #32 — Consolidate offer-history schema + price-analysis query layer

**Verdict: CANNOT VERIFY FROM THIS REPO — defer to the manager repo.** The claims
(current schema shape, whether consolidation preserves already-collected offer
history, the stored-procedure/query layer) concern a database and `src/manager.py`
that are not present here. Giving a stick/amend/replace verdict without that code
would be guessing. Re-run this evaluation in a session scoped to the manager repo.

**One code-grounded note that *is* actionable now:** whatever consolidated
offer-history schema #32 lands on should key its columns to the **actual Vast.ai
API field names** this client surfaces, so the price-analysis layer joins cleanly
to what gets collected. The authoritative field list for an *offer* is the
`Machine` dataclass (`vastai_client/models.py`) and `vast_utils.all_fields` —
notably the price/storage fields `dph_base`, `dph_total`, `storage_cost`,
`storage_total_cost`, `min_bid`, `inet_up_cost`, `inet_down_cost`, plus
`dlperf_per_dphtotal` / `flops_per_dphtotal`. Beware: the fork keeps **three**
overlapping field lists that already drift (see AR4) — pick one authoritative
source for #32 rather than copying any single list.

**Suggested labels for #32:** `P2-medium`, `enhancement`, `[arch]` prefix,
`Blocked by #31` (shares the field-name/return-shape contract).

---

# Part 2 — Architecture findings

| # | Title | Priority | Type |
| --- | --- | --- | --- |
| AR1 | Extract one `_request()` transport helper + `requests.Session` | P2 | arch |
| AR2 | Consistent return contract + a `VastAPIError` exception type | P2 | arch |
| AR3 | Use stdlib `logging`, not `loguru`, in a library | P2 | arch |
| AR4 | Single source of truth for API field metadata (3 lists drift) | P2 | arch |
| AR5 | Centralize configuration; env-var support; drop module globals | P3 | arch |
| AR6 | Fix stale upstream fork metadata (packaging + docs) | P3 | arch |
| AR7 | Restore CI (lint + type + test) | P2 | arch |
| AR8 | Decide library-vs-CLI; remove Python-2 / CLI cruft | P3 | arch |
| AR9 | Repair/modernize dev-dependency pins (prerelease `black`, ancient `ruff`) | P2 | arch |

---

## AR1 — Extract one `_request()` transport helper + a `requests.Session`

- **Labels:** `P2-medium`, `enhancement` · title prefix `[arch]`
- **File:** `vastai_client/vast_client.py` — the whole `VastClient` class.

**Problem.** Every method hand-rolls the same sequence: build URL via `apiurl`,
call `requests.get/put/delete(..., timeout=10)`, `raise_for_status()`, then a
copy-pasted `if r.status_code == 200: rj = r.json(); if rj['success']: log else
log` block. This boilerplate is duplicated in ~10 methods (`copy`,
`reboot_instance`, `start_instance`, `stop_instance`, `label_instance`,
`destroy_instance`, `execute`, `logs`, `change_bid`, `create_instance`), each a
slightly different copy (some check `status_code==200` after already raising, some
don't). There is no shared place to add auth, retries, or timeouts.

**Before → after.** Introduce a single private helper, e.g.:

```python
def _request(self, method, subpath, *, json=None, query_args=None):
    url = self.apiurl(subpath, query_args)
    resp = self._session.request(method, url, json=json, timeout=self._timeout)
    resp.raise_for_status()
    return resp
```

backed by a `requests.Session` created in `__init__`. Route every method through
it and parse the `{"success": ..., "msg": ...}` envelope in one place.

**Why it matters / enablement.** This is the backbone that makes the Phase 1 fixes
clean: the API-key-in-header fix (F1) and retry/backoff + configurable timeout
(F11) become one-line changes in `_request` instead of edits to a dozen call
sites.

**Acceptance criteria.**
- [ ] A single `_request` (or equivalent) helper performs the HTTP call, auth, timeout, and status handling.
- [ ] All request-making methods call it; no duplicated `raise_for_status` + `status_code==200` blocks remain.
- [ ] A `requests.Session` is used for connection pooling.
- [ ] Behavior of each public method is unchanged (covered by tests — see F12/AR7).

---

## AR2 — Consistent return contract + a `VastAPIError` exception type

- **Labels:** `P2-medium`, `enhancement` · title prefix `[arch]`
- **First body line:** `Blocked by #<AR1>`
- **File:** `vastai_client/vast_client.py` (all public methods); new small errors module.

**Problem.** Return types are inconsistent and force callers to guess: `search_offers`/`get_instances`
return `list[Model]`; the lifecycle methods return `bool`; `get_ssh_url` returns
`str | None`; `change_bid`/`reset_api_key`/`set_api_key` return `None`;
`create_instance` claims `-> Contract` but returns `str`/`None` (F7). On failure,
some methods raise `requests.HTTPError` (via `raise_for_status`), others log
`rj['msg']` and return `False`, silently swallowing the reason. Callers cannot
distinguish "not found" vs "auth failed" vs "rate limited".

**Before → after.** Define a small exception hierarchy (e.g. `VastAPIError`, with
subclasses for auth/rate-limit/not-found where the API distinguishes them), raise
it from the `_request` envelope handler when `success` is false, and standardize
returns: parsed model(s) on success, raise on failure — instead of `bool`/`None`
sentinels. Update docstrings to match.

**Acceptance criteria.**
- [ ] A documented exception type is raised on API-level failures (not a bare `HTTPError` or a `False`).
- [ ] Each public method documents and returns a single consistent type.
- [ ] No method silently returns `False`/`None` after logging an error envelope.

---

## AR3 — Use stdlib `logging`, not `loguru`, in a library

- **Labels:** `P2-medium`, `enhancement` · title prefix `[arch]`
- **Files:** `vastai_client/vast_client.py`, `vastai_client/vast_utils.py` (both `from loguru import logger`).

**Problem.** A *library* should not impose `loguru`'s global, pre-configured
logger on the consuming application: importing it installs a default handler and
emits at INFO for routine operations (`'starting instance {id}.'`,
`'Started. {...}'`, and — per F1 — a URL containing the API key). Applications
lose control of formatting/levels/sinks, and the library adds a hard runtime
dependency (`loguru`) that isn't even declared correctly alongside `requests` (F3).

**Before → after.** Replace `from loguru import logger` with
`logger = logging.getLogger(__name__)` and let the application configure handlers.
Downgrade routine chatter to `DEBUG`. Never log secrets (ties to F1/F2). Drop
`loguru` from dependencies.

**Acceptance criteria.**
- [ ] The library uses `logging.getLogger(__name__)`; no `loguru` import remains.
- [ ] No handler/sink is configured at import time.
- [ ] Routine per-call messages are `DEBUG`; no secret is ever logged.

---

## AR4 — Single source of truth for API field metadata

- **Labels:** `P2-medium`, `enhancement` · title prefix `[arch]`
- **Files:** `vastai_client/models.py` (`Machine`, `Instance` attrs), `vastai_client/vast_utils.py` (`fields`, `all_fields`, `field_alias`, `field_multiplier`).

**Problem.** The set of Vast.ai fields is defined **three+ times**: the `Machine`/
`Instance` dataclass attributes, the `fields` set (used to warn on unknown query
fields), and the `all_fields` list — plus two separate `field_alias` maps (one in
`vast_client.search_offers`, one in `vast_utils`) that already disagree
(`reliability`→`reliability` vs `reliability`→`reliability2`). These drift: a field
present in `Machine` may be absent from `fields`, so a valid query field spuriously
warns, and sort aliasing differs from query aliasing (contributing to F9). It also
makes the schema work for #32 error-prone (which list is authoritative?).

**Before → after.** Derive the query-validation `fields` set and the alias/
multiplier tables from one declaration (or generate the dataclasses and the sets
from a single source), and unify the two `field_alias` maps into one.

**Acceptance criteria.**
- [ ] There is one authoritative field/alias/multiplier definition; the others are derived from it or removed.
- [ ] Query aliasing and sort aliasing use the same map.
- [ ] A valid query field that exists on `Machine` never triggers the "Unrecognized field" warning.

---

## AR5 — Centralize configuration; add env-var support; drop module globals

- **Labels:** `P3-low`, `enhancement` · title prefix `[arch]`
- **File:** `vastai_client/vast_client.py` (module globals `server_url_default`, `api_key_file`; `__init__`).

**Problem.** Configuration is scattered and partly global: `server_url_default`
and `api_key_file` are module-level constants; the request timeout is a hard-coded
literal `10` in every call (F11); there is no environment-variable fallback
(`VAST_API_KEY`, base URL), which is the norm for API clients and for the
containerized manager. The module-global `api_key_file` is also used directly
inside `set_api_key`, so it ignores a per-instance `api_key_file`.

**Before → after.** Resolve config in `__init__` from explicit args → environment
variables → documented defaults; store `url`, `api_key_file`, and a new `timeout`
on the instance; make `set_api_key` honor the instance's `api_key_file`.

**Acceptance criteria.**
- [ ] `VAST_API_KEY` (and optionally base-URL / timeout env vars) are honored when args are omitted.
- [ ] `timeout` is an instance attribute, not a literal (coordinates with F11).
- [ ] `set_api_key` writes to the instance's configured key file, not the module global.

---

## AR6 — Fix stale upstream fork metadata (packaging + docs)

- **Labels:** `P3-low`, `enhancement` · title prefix `[arch]`
- **Files:** `pyproject.toml`, `docs/conf.py`, `README.md`, `.readthedocs.yml`.

**Problem.** The fork still advertises upstream identity and stale status:

- `pyproject.toml`: `authors = ["Georgiy Kozhevnikov"]`,
  `repository = "https://github.com/Barahlush/vastai-client"`,
  `Development Status :: 3 - Alpha`, `keywords = []`, and no `Programming Language
  :: Python :: 3.x` classifiers.
- `docs/conf.py`: `copyright = '2023, Barahlush'`, `author = 'Barahlush'`; also
  `autodoc_member_order` is assigned twice (lines 66 and 68).
- `README.md`: license link points to `Barahlush/vastai-client`.
- `.readthedocs.yml`: a brittle venv-activation hack
  (`. "$(pwd | rev | sed 's/stuokcehc/svne/' | rev)/bin/activate"`) that will
  break if RTD changes its path layout.

**Before → after.** Update authorship/repository/copyright to reflect this fork
(or intentionally document that it tracks upstream), set an accurate development
status and Python classifiers, remove the duplicate `autodoc_member_order`, and
replace the RTD path hack with a supported RTD Poetry build.

**Acceptance criteria.**
- [ ] `repository`, `authors`, and docs `copyright`/`author` are correct for this fork.
- [ ] Python version classifiers are present and match the real floor (see F4).
- [ ] Duplicate `autodoc_member_order` removed; RTD build no longer relies on the `rev|sed` path hack.

---

## AR7 — Restore CI (lint + type-check + tests)

- **Labels:** `P2-medium`, `enhancement` · title prefix `[arch]`
- **First body line:** `Blocked by #<F12>`  (tests must be able to pass first)
- **Files:** `.github/workflows/` (none currently — the `test.yml` workflow was deleted in commit `e5349fb`).

**Problem.** There is no CI: the only workflow was removed, so nothing runs
`make lint` / `make test` on push or PR. Regressions like the Phase 1 bugs
(broken import on <3.10, missing `requests`, crash paths) would ship unnoticed.
`dependabot.yml` still opens dependency PRs that nothing tests.

**Before → after.** Add a GitHub Actions workflow that runs `make lint` (mypy +
ruff + doc8) and `make unit` (pytest) on a supported Python matrix. This is
gated on F12 (the coverage config must be made passable and a test suite must
exist) — otherwise CI is red by construction.

**Acceptance criteria.**
- [ ] A workflow runs lint + type-check + tests on push and PR.
- [ ] The matrix matches the real supported Python versions (see F4).
- [ ] CI is green on `main` after F12 lands.

---

## AR8 — Decide library-vs-CLI; remove Python-2 / CLI cruft

- **Labels:** `P3-low`, `enhancement` · title prefix `[arch]`
- **Files:** `vastai_client/vast_client.py`, `vastai_client/vast_utils.py`, `pyproject.toml`.

**Problem.** The code is a library (README: "can only be used through the command
line … this package provides a Python client"), but it carries CLI/Python-2
residue from the upstream `vast.py`: `raw_input`/`input` shims,
`from __future__ import print_function, unicode_literals`, `quote_plus` 2/3
fallback, `JSONDecodeError` fallback, and docstrings that show `./vast search
offers …` command-line invocations that don't exist here. There is no
`console_scripts` entry point, so the CLI framing is misleading.

**Before → after.** Commit to "library": delete the Python-2 shims and CLI-style
docstrings (rewrite examples as Python), **or**, if a CLI is wanted, add a real
`[tool.poetry.scripts]` entry point and a thin CLI module. (Overlaps F4 and F14
from Phase 1 — coordinate to avoid conflicting edits.)

**Acceptance criteria.**
- [ ] Python-2 compatibility shims are removed.
- [ ] Docstring examples reflect the actual Python API (no phantom `./vast` CLI), **or** a real CLI entry point exists.

---

## AR9 — Repair/modernize dev-dependency pins

- **Labels:** `P2-medium`, `enhancement` · title prefix `[arch]`
- **File:** `pyproject.toml` (`[tool.poetry.group.*.dependencies]`).

**Problem.** Dev tooling pins are prerelease and/or ancient, which the workspace
policy flags (no release candidates / prereleases in pins):

- `black = {version = "^23.1a1", allow-prereleases = true}` — floors on a 2023
  **alpha** and opts into prereleases.
- `ruff = "^0.0.223"` — a pre-1.0, ~2023 ruff, hundreds of releases behind.
- `mypy = "^0.982"`, `wemake-python-styleguide = "^0.17"`, `nitpick = "^0.32"`,
  `safety = "^2.3"` — all well behind current.

Stale linters/formatters produce inconsistent results across contributor machines
and can't lint modern syntax (relevant given F4's 3.10+ syntax).

**Before → after.** Move to current stable releases (e.g. a maintained `black`
without `allow-prereleases`, current `ruff`, current `mypy`), regenerate
`poetry.lock`, and re-run `make lint`. Remove `allow-prereleases` unless a stable
release genuinely doesn't exist.

**Acceptance criteria.**
- [ ] No dependency pin floors on an alpha/beta/rc, and `allow-prereleases` is removed where a stable exists.
- [ ] `black`, `ruff`, `mypy` are on current stable majors; `poetry.lock` regenerated.
- [ ] `make lint` passes with the updated toolchain.

---

## Dedupe / cross-reference map

- AR1 (transport helper) **enables** F1 (auth header) and F11 (retry/timeout).
- AR2 (return contract) **overlaps** F7 (`create_instance` return type) — fix together.
- AR3 (stdlib logging) **relates to** F1/F2 (secrets in logs/stdout) and F3 (deps).
- AR4 (field metadata) **relates to** F9 (alias duplication) and Proposal #32.
- AR5 (config/timeout) **coordinates with** F11.
- AR7 (CI) **blocked by** F12 (tests must pass first).
- AR8 (library-vs-CLI) **overlaps** F4 and F14.
- Nothing here duplicates a Phase 1 issue; each AR is an architecture/best-practice
  item, not a bug already filed in `05a`.

*Generated by the July 2026 review campaign, phase `05b-avastai-arch`. This is the
final phase for this repo. Next: `06a-artofwar-uxplay-baseline.md` (next repo).*
