# vastai-client — Overview

## What this project is

`vastai-client` is a small Python client library for the [Vast.ai](https://vast.ai)
GPU cloud rental marketplace. It wraps the Vast.ai public REST API
(`https://console.vast.ai/api/v0`) so you can search GPU offers, create / stop /
destroy instances, copy files, stream logs, and manage bid prices
programmatically from Python — an alternative to the official command-line
`vast` tool.

Distributed on PyPI as `vastai-client`; imported as `vastai_client`.

## Repository layout

| Path | Role |
| --- | --- |
| `vastai_client/__init__.py` | Public export — re-exports `VastClient`. |
| `vastai_client/vast_client.py` | The `VastClient` class; every API call lives here. **Primary entry point.** |
| `vastai_client/vast_utils.py` | Parsing helpers (`parse_query`, `parse_vast_url`, `parse_env`) plus the field-alias / unit-multiplier / known-field tables. |
| `vastai_client/models.py` | `dataclass` response models: `Machine` (an offer), `Instance` (a running/created instance), `Contract` (create result), and the `QueryType` alias. |
| `docs/` | Sphinx docs (published via ReadTheDocs). |
| `pyproject.toml`, `setup.cfg`, `Makefile` | Poetry packaging + lint/test/type config. |

## Key component: `VastClient`

Constructor (`vast_client.py`):

- `VastClient(api_key=None, url="https://console.vast.ai", api_key_file="~/.vast_api_key")`.
- If `api_key` is `None`, the key is read from `api_key_file`; a `ValueError` is
  raised when neither a key nor the file is available.
- `apiurl(subpath, query_args)` builds
  `"{url}/api/v0{subpath}?...&api_key=<key>"` — the API key is appended as a URL
  **query parameter** on every request.

Main methods (all thin wrappers over `requests`, `timeout=10`, `raise_for_status()`):

- **Discovery:** `search_offers(...) -> list[Machine]`, `get_instances() -> list[Instance]`,
  `get_hosted_machines()` / `show_hosted_machines()` (host-side).
- **Lifecycle:** `create_instance(...)`, `start_instance(id)`, `stop_instance(id)`,
  `reboot_instance(id)`, `destroy_instance(id)`, `label_instance(id, label)`,
  `change_bid(id, price)`.
- **Access & ops:** `ssh_url(id)` / `scp_url(id)` / `get_ssh_url(id, proto)`,
  `copy(src, dst)`, `execute(id, cmd)`, `logs(id, tail)`.
- **Key management:** `set_api_key(k)` (writes to the key file), `reset_api_key()`.

Responses are decoded into dataclasses with `dacite.from_dict`. Every model field
is `Optional`, so reads tolerate missing keys / schema drift.

## Query language (`search_offers` → `parse_query`)

Offers are filtered with a string mini-language, e.g.
`reliability > 0.98 num_gpus=1 gpu_name=RTX_3090`. `parse_query` (in
`vast_utils.py`):

1. tokenizes the string with a regex,
2. maps operators (`>`, `>=`, `in`, `notin`, …) to API names (`gt`, `gte`, `in`, `notin`),
3. aliases some field names (`dph`→`dph_total`, `reliability`→`reliability2`,
   `cuda_vers`→`cuda_max_good`, `dlperf_usd`→`dlperf_per_dphtotal`, …),
4. multiplies some units (`gpu_ram` / `cpu_ram` ×1000 for GB→MB, `duration`
   days→seconds).

The result is JSON-encoded into the `q` URL parameter. `sort_order` is parsed
separately into `[[field, "asc"|"desc"], …]`.

## How to use

```python
from vastai_client import VastClient

client = VastClient(api_key="…")               # or store the key in ~/.vast_api_key
offers = client.search_offers(
    search_query="reliability > 0.98 num_gpus=1 gpu_name=RTX_3090",
    sort_order="dph-",
)
client.create_instance(id=offers[0].id, image="pytorch/pytorch", ssh=True)
```

## How to develop

- Install with Poetry: `poetry install`. Runtime deps declared today: `loguru`,
  `dacite`. (`requests` is imported but **not** declared — see review findings.)
- `make lint` — mypy + ruff + doc8.
- `make unit` — pytest.  `make test` — lint + package + unit.  `make package` —
  `poetry check` + `pip check` + `safety` report.
- Docs: Sphinx under `docs/` (`cd docs && make html`), published on ReadTheDocs.

## Key numbers

- ~690 LOC across 4 modules; `vast_client.py` (~686 lines) is the bulk.
- **0 tests** in the repo, despite `--cov-fail-under=100` configured in `setup.cfg`.
- API base path `/api/v0`; default host `https://console.vast.ai`; request
  timeout 10 s; **no retries / backoff**.
- Declared Python support is `^3.7`, but the code uses 3.10+ syntax
  (`X | Y` unions) at runtime — see review findings.

> Accuracy note: this document was written during the July 2026 review campaign
> to match the code as it exists on `main`. Items flagged "see review findings"
> are tracked in `docs/review-campaign-findings-05a-avastai-review.md`.
