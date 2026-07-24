# Review campaign 2026-07 — Phase 1/2 findings (`05a-avastai-review`)

**Repo:** `christianha1111/vastai_client`  ·  **Default branch:** `main`  ·  **Date:** 2026-07-24

> **Why this file exists (read first).** The campaign asks every finding to be
> filed as a GitHub issue. **GitHub Issues are disabled on this repository**
> (`POST /issues` → `410 Issues has been disabled in this repository`), and
> direct REST label/issue creation is blocked by the session proxy, so no
> tracking issue, labels, or per-finding issues could be created. Per the
> campaign's documented fallback, all findings are written here instead. **To
> file them:** enable Issues (Repo → Settings → Features → Issues), create the
> five labels below, then open one issue per finding using the title/body/labels
> as written.
>
> **Scope note.** This repo is the small pure-Python **vast.ai client library**
> (`vastai_client/`, 4 modules, ~690 LOC), *not* the "avastai-manager"
> application in the campaign brief. There is no `src/manager.py`, no database /
> stored procedures, no Dockerfile / Mako / Shell, and no pre-existing issues
> (including no `#31` / `#32`). Findings are filed against the code that is
> actually present. This repo appears to *be* the `vastai_client` fork that the
> brief's issue #31 (in the manager repo) proposes replacing.

## Secrets scan result

**No secrets found.** Grepped the working tree and **all 15 history revisions**
for `api_key`/`token`/`secret`/`password`, private-key headers, `AKIA`, `ghp_`,
`sk-`, `xox`, DB connection strings, etc. The only pattern hits were `poetry.lock`
SHA-256 hashes and a template git SHA in `README.md`. The two files deleted in
history (`.vscode/settings.json`, `.github/workflows/test.yml`) contain no
credentials. No `.env`, `.pem`, `.netrc`, or key files are tracked. **No P0
rotation issue is needed.** (Note: findings F1 and F2 below concern the code
*emitting* the user's live credentials to logs/stdout at runtime — a different
class of problem from a committed secret.)

## Labels to create (campaign-standard)

| Label | Color | Meaning |
| --- | --- | --- |
| `P0-critical` | `#b60205` | leaked secrets, exploitable vulns, data-loss bugs |
| `P1-high` | `#d93f0b` | significant bugs, security hardening, architectural blockers |
| `P2-medium` | `#fbca04` | architecture improvements, refactors, best-practice |
| `P3-low` | `#0e8a16` | feature ideas, nice-to-haves |
| `security` | `#ee0701` | security-related (used together with a P label) |

## Findings summary

| # | Title | Priority | Type |
| --- | --- | --- | --- |
| F1 | API key sent in URL query string; `change_bid` logs the full URL | P1 | security, bug |
| F2 | `create_instance` prints request payload incl. docker `image_login` to stdout | P1 | security, bug |
| F3 | `requests` imported but not declared as a dependency → install is broken | P1 | bug |
| F4 | 3.10+ syntax at runtime breaks import on Python < 3.10 (declared `^3.7`) | P1 | bug |
| F5 | `parse_vast_url` raises `UnboundLocalError` for paths without `:` | P1 | bug |
| F6 | `get_ssh_url` crashes on unknown instance id / missing fields / id `0` | P1 | bug |
| F7 | `create_instance` declared `-> Contract` but returns `str` / `None` | P1 | bug |
| F8 | `create_instance` direct-jupyter runtype typo `jupyter_direc` | P1 | bug |
| F9 | `parse_query` leaves a duplicate filter under the pre-alias field name | P2 | bug |
| F10 | `parse_env` silently drops all `-e`/`-p` options on any malformed token | P2 | bug |
| F11 | No retry/backoff; hard-coded 10 s timeout not configurable | P2 | bug |
| F12 | Test/CI config can never pass (`--cov-fail-under=100`, zero tests) | P2 | bug |
| F13 | `search_offers` `storage` parameter documented but never used | P3 | bug |
| F14 | Code cleanup: `json` shadowing, dead branches, `'fml'` log, py2 cruft | P3 | bug |

---

## F1 — API key sent in URL query string; `change_bid` logs the full URL (with key)

- **Labels:** `P1-high`, `security`, `bug`
- **Files/functions:** `vastai_client/vast_client.py` — `VastClient.apiurl` (line ~86), `VastClient.change_bid` (line ~663).

**Problem.** `apiurl()` appends the API key to every request URL as a query
parameter:

```python
query_args["api_key"] = self.api_key
```

Secrets in URLs leak into server access logs, proxies, and any error reporting.
Worse, `change_bid` logs the full URL — including the key — at INFO level:

```python
url = self.apiurl('/instances/bid_price/{id}/'.format(id=id))
logger.info(f'URL: {url}')   # <-- writes ...&api_key=<KEY> to the log
```

**Before → after.**
- Send the key in an `Authorization: Bearer <key>` header (Vast.ai accepts this)
  instead of the query string, so it never appears in a URL.
- If the query-param transport must stay, at minimum stop logging any URL that
  contains the key (remove the `logger.info(f'URL: {url}')` line or log
  `subpath`/`id` only).

**Acceptance criteria.**
- [ ] The API key no longer appears in any request URL (moved to a header), *or* no code path logs/prints a URL containing `api_key=`.
- [ ] `change_bid` no longer logs the full URL.
- [ ] Grep of the codebase for `logger.*url` / `print(*url*)` shows no path that emits the key.

---

## F2 — `create_instance` prints full request payload (incl. docker `image_login`) to stdout

- **Labels:** `P1-high`, `security`, `bug`
- **File/function:** `vastai_client/vast_client.py` — `VastClient.create_instance` (lines ~603–622 and ~651).

**Problem.** Debug `print()` statements dump the entire request body to stdout,
including `image_login` — the docker registry credentials passed for private-repo
auth (`'login (str): docker login arguments for private repo authentication'`):

```python
print ("\n")
print ({
        'client_id': 'me',
        'image': image,
        ...
        'image_login': login,      # docker registry username/password
        ...
    })
print ("\n")
...
print (f"rows:++++++======={rows}")
```

Any private-registry credential the caller passes is written to stdout (and thus
CI logs, terminals, captured output).

**Before → after.** Remove all `print(...)` debugging from `create_instance`. If a
debug view of the payload is wanted, use `logger.debug(...)` with `image_login`
redacted.

**Acceptance criteria.**
- [ ] No `print(` calls remain in `create_instance`.
- [ ] The docker `login` / `image_login` value is never written to stdout or logs.
- [ ] Creating an instance produces no stray payload dump on stdout.

---

## F3 — `requests` is imported but not declared as a dependency (install is broken)

- **Labels:** `P1-high`, `bug`
- **Files:** `pyproject.toml` (`[tool.poetry.dependencies]`), `vastai_client/vast_client.py` (line 13, `import requests`).

**Problem.** `vast_client.py` does `import requests`, but `pyproject.toml` only
declares `loguru` and `dacite` as runtime dependencies:

```toml
[tool.poetry.dependencies]
python = "^3.7"
loguru = "^0.6.0"
dacite = "^1.7.0"
```

Neither `loguru` nor `dacite` pulls in `requests`. After a clean
`pip install vastai-client`, `import vastai_client` raises
`ModuleNotFoundError: No module named 'requests'`. (`types-requests` under
`[tool.poetry.group.dev.dependencies]` is a type stub, not the runtime library.)

**Before → after.** Add `requests` (e.g. `requests = "^2.28"`) to
`[tool.poetry.dependencies]` and regenerate `poetry.lock`.

**Acceptance criteria.**
- [ ] `requests` appears in `[tool.poetry.dependencies]`.
- [ ] `poetry.lock` is updated.
- [ ] In a fresh venv, `pip install .` then `python -c "import vastai_client"` succeeds.

---

## F4 — 3.10+ syntax at runtime breaks import on Python < 3.10 (package declares `^3.7`)

- **Labels:** `P1-high`, `bug`
- **Files:** `vastai_client/models.py` (line 3), `vastai_client/vast_client.py` (function signatures, e.g. lines 45–50), `pyproject.toml`.

**Problem.** The package targets `python = "^3.7"` (and the old CI matrix tested
3.7–3.10), but uses PEP 604 `X | Y` unions **evaluated at runtime**:

- `models.py:3`
  ```python
  QueryType = dict[str, bool | str | list[list[str]] | dict[str, str | bool]]
  ```
  This is a module-level expression; on Python 3.7–3.9 it raises
  `TypeError: unsupported operand type(s) for |: 'type' and 'type'` at import.
- Function annotations such as `api_key: str | None = None` are evaluated at
  definition time (there is `from __future__ import print_function, unicode_literals`
  but **not** `from __future__ import annotations`), so they also raise on < 3.10.

Net effect: `import vastai_client` fails on every declared-supported version below 3.10.

**Before → after (pick one).**
- Bump the floor to `python = "^3.10"` in `pyproject.toml` (and any CI matrix), **or**
- Add `from __future__ import annotations` to every module *and* rewrite the
  `models.py` `QueryType` alias with `typing.Dict` / `typing.Union` (the future
  import does **not** fix that runtime alias).

**Acceptance criteria.**
- [ ] `pyproject.toml` Python constraint matches the syntax actually used.
- [ ] `import vastai_client` succeeds on the lowest declared Python version.
- [ ] If staying `^3.7`, `models.py` uses `typing`-based generics and all modules import cleanly on 3.7.

---

## F5 — `parse_vast_url` raises `UnboundLocalError` for paths without `:`

- **Labels:** `P1-high`, `bug`
- **File/function:** `vastai_client/vast_utils.py` — `parse_vast_url` (lines ~131–162); caller `VastClient.copy` (`vast_client.py` ~114).

**Problem.** `instance_id` is only assigned inside the `if ":" in url_str:` block,
but the function always returns it:

```python
def parse_vast_url(url_str):
    path = url_str
    if ":" in url_str:
        ...
        instance_id = int(instance_id_str)
    ...
    return (instance_id, path)   # UnboundLocalError when url_str has no ':'
```

`copy(src, dst)` calls `parse_vast_url` on **both** arguments, so a local path
with no instance id (e.g. `copy("/home/me/data", "5:/workspace")`) crashes with
`UnboundLocalError: local variable 'instance_id' referenced before assignment`
instead of a clean value/error.

**Before → after.** Initialize `instance_id` for the no-colon case (e.g.
`instance_id = None` / a sentinel meaning "local path") and define the intended
contract for local paths, or raise a clear `ValueError` naming the bad argument.

**Acceptance criteria.**
- [ ] `parse_vast_url("/home/me/data")` returns a defined value or raises a descriptive `ValueError`, never `UnboundLocalError`.
- [ ] `copy` with a local source and a remote destination behaves as documented.
- [ ] A regression test covers the colon-less path.

---

## F6 — `get_ssh_url` crashes on unknown instance id, missing fields, or id `0`

- **Labels:** `P1-high`, `bug`
- **File/function:** `vastai_client/vast_client.py` — `get_ssh_url` (lines ~293–315); callers `ssh_url`, `scp_url`.

**Problem.**

```python
if instance_id:
    (instance,) = [r for r in rows if r['id'] == instance_id]   # (A)
elif len(rows) > 1:
    ...
else:
    (instance,) = rows                                           # (B)
return f'{protocol}root@{instance["ssh_host"]}:{instance["ssh_port"]}'  # (C)
```

- (A) If `instance_id` matches no running instance, the list is empty and the
  tuple unpack raises `ValueError: not enough values to unpack (expected 1, got 0)`.
- (B) `instance_id == 0` is falsy, so a real id of `0` skips the lookup and takes
  the "single instance" branch.
- (C) `ssh_host` / `ssh_port` are accessed with `[...]`; for an instance that has
  no SSH endpoint yet they raise `KeyError` (the API may omit them — the model
  marks both `Optional`).

**Before → after.** Look the instance up defensively (e.g. `next((r for r in rows
if r['id'] == instance_id), None)`), return `None` / raise a clear error when not
found, treat `instance_id` with an explicit `is not None` check, and use `.get()`
with a helpful message when `ssh_host` / `ssh_port` are absent.

**Acceptance criteria.**
- [ ] `get_ssh_url(<unknown id>, "ssh://")` returns `None` or raises a descriptive error, not `ValueError`.
- [ ] `instance_id == 0` is handled the same as any other explicit id.
- [ ] Missing `ssh_host` / `ssh_port` yields a clear message instead of `KeyError`.

---

## F7 — `create_instance` declared `-> Contract` but returns `str` / `None`

- **Labels:** `P1-high`, `bug`
- **File/function:** `vastai_client/vast_client.py` — `create_instance` (signature line ~555; returns line ~593 and ~652).

**Problem.** The signature promises a `Contract`, but the body returns a string or
`None`:

```python
def create_instance(...) -> Contract:
    ...
    if jupyter and runtype == 'args':
        logger.error("Error: Can't use 'jupyter' and 'args' together. ...",
                     file=sys.stderr)   # note: loguru ignores file=; wrong kwarg
        return None                     # <-- not a Contract
    ...
    return str(r.json())                # <-- a str, not a Contract
```

Any caller relying on the documented type (`contract.new_contract`,
`contract.success`) breaks — a `str` has no such attributes, and `None`
dereferences raise `AttributeError`. The `Contract` dataclass and the commented-out
`from_dict(data_class=Contract, ...)` show the intended return.

**Before → after.** Build and return a `Contract` via
`from_dict(data_class=Contract, data=r.json())` (or construct it directly). On the
jupyter/args conflict, raise `ValueError` rather than returning `None` (and drop
the invalid `file=` kwarg — `logger.error` takes no `file`).

**Acceptance criteria.**
- [ ] `create_instance` returns a `Contract` on success.
- [ ] The jupyter+args conflict raises a clear exception instead of returning `None`.
- [ ] The `file=sys.stderr` argument to `logger.error` is removed.

---

## F8 — `create_instance` direct-jupyter runtype typo `jupyter_direc`

- **Labels:** `P1-high`, `bug`
- **File/function:** `vastai_client/vast_client.py` — `create_instance` (lines ~594–599).

**Problem.** For a direct Jupyter instance the runtype string is misspelled
(missing the trailing `t`):

```python
if jupyter:
    runtype = (
        'jupyter_direc ssh_direct ssh_proxy'   # <-- should be 'jupyter_direct ...'
        if direct
        else 'jupyter_proxy ssh_proxy'
    )
```

Compare the SSH branch (`'ssh_direct ssh_proxy'`) — the token should be
`jupyter_direct`. As written, `create_instance(..., jupyter=True, direct=True)`
sends an invalid `runtype` to the create-instance API, which may be rejected or
mis-provisioned — and this is a real-money instance-creation path.

**Before → after.** `'jupyter_direc ...'` → `'jupyter_direct ssh_direct ssh_proxy'`.

**Acceptance criteria.**
- [ ] The direct-jupyter runtype reads `jupyter_direct ssh_direct ssh_proxy`.
- [ ] A test asserts the runtype string for `jupyter=True, direct=True`.

---

## F9 — `parse_query` leaves a duplicate filter under the pre-alias field name

- **Labels:** `P2-medium`, `bug`
- **File/function:** `vastai_client/vast_utils.py` — `parse_query` (lines ~78–128).

**Problem.** The result dict is keyed under the **original** field name before the
alias is applied, then re-keyed under the alias — leaving both:

```python
if field not in res:
    res[field] = {}          # keyed under original name, e.g. 'reliability'
v = res[field]
...
if field in field_alias:
    field = field_alias[field]   # field -> 'reliability2'
...
v[op_name] = value.replace('_', ' ')  # mutates res['reliability']
res[field] = v                        # also sets res['reliability2'] = same dict
```

For the documented example `reliability > 0.98`, the query dict becomes
`{'reliability': {'gt': '0.98'}, 'reliability2': {'gt': '0.98'}}` — a stray
`reliability` filter the API does not recognize is sent alongside the correct
`reliability2`. This affects **every** aliased field: `dph`, `reliability`,
`cuda_vers`, `dlperf_usd`, `flops_usd`, `display_active` — i.e. most real queries.
(Related: `search_offers` keeps its own separate `field_alias` for `sort_order`
where `reliability` maps to `reliability` rather than `reliability2`, so sorting by
`reliability` also uses a name the API may not know.)

**Before → after.** Resolve the alias **before** creating/looking up the dict key,
so only the aliased key exists in `res`. Reconcile the two `field_alias` tables so
query and sort aliasing agree.

**Acceptance criteria.**
- [ ] `parse_query("reliability > 0.98")` returns `{'reliability2': {'gt': '0.98'}}` with no `reliability` key.
- [ ] No aliased field leaves a duplicate/stray entry.
- [ ] Query-field and sort-field aliasing use a single consistent mapping.

---

## F10 — `parse_env` silently drops all `-e`/`-p` options on any malformed token

- **Labels:** `P2-medium`, `bug`
- **File/function:** `vastai_client/vast_utils.py` — `parse_env` (lines ~165–204).

**Problem.** On the first token that doesn't fit the expected `-e KEY=VAL` /
`-p a:b` shape, the function `return`s the dict built **so far** (often empty) with
no error:

```python
for e in env:
    if prev is None:
        if (e == "-e") or (e == "-p"):
            prev = e
        else:
            return result        # silently stops on unexpected token
    else:
        if prev == "-p":
            ...
            else:
                return result    # silently stops
        elif prev == "-e":
            ...
            else:
                return result    # silently stops
```

A caller who passes a slightly-off env string to `create_instance` gets some or
all of their environment variables / port mappings silently discarded — the
instance launches misconfigured with no warning. It also assumes `KEY=VAL` always
contains `=` (`kv = e.split('='); result[kv[0]] = kv[1]` → `IndexError` if a bare
token slips through).

**Before → after.** Fail loudly on malformed input (raise `ValueError` naming the
bad token) rather than returning a partial dict, and guard the `split('=')`.

**Acceptance criteria.**
- [ ] Malformed env input raises a descriptive `ValueError` instead of silently returning `{}`/partial.
- [ ] A valid string like `-e A=1 -e B=2 -p 8080:8080` parses fully.
- [ ] No `IndexError` is possible from the `split('=')`.

---

## F11 — No retry/backoff; hard-coded 10 s timeout not configurable

- **Labels:** `P2-medium`, `bug`
- **File/function:** `vastai_client/vast_client.py` — every `requests.*(..., timeout=10)` call.

**Problem.** All HTTP calls use a literal `timeout=10` and no retry logic. The
`search_offers` docstring even notes some requests are "more heavily rate limited",
yet a `429` or transient `5xx` immediately raises via `raise_for_status()` with no
backoff. For a client that creates/destroys billable GPU instances, a transient
failure mid-operation can leave the caller unsure whether an action took effect.

**Before → after.** Make the timeout configurable (constructor arg / per-call), and
add bounded retry with exponential backoff for idempotent GETs and `429`/`5xx`
responses (e.g. a `requests.Session` with `urllib3` `Retry`). Be careful **not** to
blindly retry non-idempotent create/destroy calls.

**Acceptance criteria.**
- [ ] Request timeout is configurable rather than hard-coded.
- [ ] Read/list calls retry with backoff on `429`/`5xx`.
- [ ] Instance-mutating calls document their retry behavior (no accidental double create/destroy).

---

## F12 — Test/CI configuration can never pass (`--cov-fail-under=100`, zero tests)

- **Labels:** `P2-medium`, `bug`
- **Files:** `setup.cfg` (`[tool:pytest] addopts`), repo root (no `tests/` directory).

**Problem.** `setup.cfg` enforces `--cov-fail-under=100` and `--doctest-modules`,
but the repo has **no tests** and the docstrings contain no real doctests
(`>>>` examples). Running `pytest` / `make unit` therefore collects ~nothing,
reports ~0 % coverage, and fails the 100 % gate — `make test` cannot pass. (The
GitHub Actions workflow that ran `make test` was deleted in commit `e5349fb`, so
this is currently unenforced, but the config is still broken for anyone who runs it.)

**Before → after.** Add a `tests/` suite covering the parsing helpers (F5, F9, F10)
and the client methods (mock `requests`), and set a realistic initial
`--cov-fail-under` that the suite actually meets (raise it as coverage grows).
Restore a CI workflow once tests pass.

**Acceptance criteria.**
- [ ] `pytest` passes locally with the configured coverage gate.
- [ ] At least the `vast_utils` parsers have unit tests.
- [ ] `--cov-fail-under` reflects a threshold the suite meets.

---

## F13 — `search_offers` `storage` parameter is documented but never used

- **Labels:** `P3-low`, `bug`
- **File/function:** `vastai_client/vast_client.py` — `search_offers` (param `storage: float = 5.0`, line ~145).

**Problem.** `search_offers` accepts and documents
`storage (float): Amount of storage to use for pricing, in GiB`, but the value is
never referenced in the body — it is silently ignored, so storage-adjusted pricing
always uses the server default regardless of what the caller passes.

**Before → after.** Either include `storage` in the query sent to the API (the
official `vast` search passes it into the `q` payload), or remove the parameter and
its docstring line so the signature doesn't promise behavior it doesn't deliver.

**Acceptance criteria.**
- [ ] `storage` measurably affects the request, **or** the parameter is removed.
- [ ] Docstring and behavior agree.

---

## F14 — Code cleanup (grouped low-priority)

- **Labels:** `P3-low`, `bug`
- **Files:** `vastai_client/vast_client.py`, `vastai_client/vast_utils.py`, `vastai_client/models.py`.

Grouped minor issues, each safe and independent:

1. **`logs()` shadows the stdlib `json` module** — `vast_client.py` ~509 does
   `json = {}` inside `logs`, rebinding the module name in that scope; any later
   `json.*` use there would break. Rename the local (e.g. `payload`).
2. **Dead `else` branches after `raise_for_status()`** — many methods do
   `r.raise_for_status()` then `if r.status_code == 200: ... else: ...`; the
   `else` is unreachable (non-2xx already raised). Simplify.
3. **`reset_api_key` logs `'fml'`** (`vast_client.py` ~670) — unprofessional debug
   string; remove.
4. **`logger.error(..., file=sys.stderr)`** in `create_instance` — `logger.error`
   takes no `file` kwarg (loguru); it's silently ineffective. Remove (see F7).
5. **Dead Python-2 compatibility shims** — `from __future__ import ...`,
   `raw_input`, the `quote_plus` and `JSONDecodeError` `try/except` fallbacks; the
   code is Python-3-only (see F4). Remove.
6. **Commented-out code / stray debug** — e.g. `#print (query)`,
   `# print (r.json())`, commented `from_dict` lines. Remove or convert to
   `logger.debug`.

**Acceptance criteria.**
- [ ] No local variable shadows the `json` module.
- [ ] No unreachable post-`raise_for_status` branches remain (or they're intentionally documented).
- [ ] Debug strings (`'fml'`), the invalid `file=` kwarg, dead py2 shims, and commented-out code are removed.

---

*Generated by the July 2026 review campaign, phase `05a-avastai-review`. Next
phase: `05b-avastai-arch.md` (architecture + features + evaluate #31/#32).*
