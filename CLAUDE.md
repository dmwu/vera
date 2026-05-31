# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Vera is

Vera is a high-fidelity, multi-cloud emulator that runs locally. It mimics cloud
provider APIs so that standard CLIs (`aws`, `gcloud`), SDKs, and Terraform behave
as they would against the real cloud — but everything happens in-memory on the
local machine, with no credentials, cost, or cleanup. Two emulators ship today,
each an independent, self-contained Python/Flask app:

- `emulators/aws-ec2/` — emulates the **Amazon EC2 API** (89 resource types). Query-protocol, XML responses, served on port **5003**.
- `emulators/google-compute/` — emulates the **GCP Compute API** (91 resource types). REST, JSON responses, served on port **9100**.

The repo root only orchestrates the two: `docker-compose.yml`, and the
`vera-env.sh` / `vera-env.ps1` scripts that point standard CLIs at the emulators.

## Running

```bash
# Both emulators via Docker (aws → 5003, gcp → 9100)
docker compose up -d
docker compose up -d vera-aws       # AWS only
docker compose up -d vera-gcp       # GCP only

# Route your shell's standard CLIs at the running emulators
source ./vera-env.sh                # macOS/Linux  (sets AWS_ENDPOINT_URL, CLOUDSDK_* etc.)
. .\vera-env.ps1                    # Windows — re-run per new terminal
```

Local (per-emulator) workflow — run from inside the emulator directory:

```bash
cd emulators/aws-ec2          # or emulators/google-compute
./install.sh                  # one-time: uv sync + install CLI/Terraform + generate wrapper scripts
uv run main.py                # start the Flask server (foreground)
```

`install.sh` creates a `.venv` (via `uv`), installs the real provider CLI if
missing, and generates **drop-in wrapper scripts** in `.venv/bin/` that inject
the emulator endpoint and fake credentials:

- AWS: `awscli` (wraps `aws --endpoint-url=… --profile vera`) and `terlocal` (wraps `terraform`, writes a `_vera_override.tf` provider override pointing `ec2` at the emulator).
- GCP: `gcpcli` (wraps `gcloud compute`, using an isolated gcloud config dir + static fake access token so it never prompts for login).

Invoke them with `uv run awscli …` / `uv run gcpcli …`, or `source .venv/bin/activate` then call them directly.

Server host/port are overridable: AWS reads `VERA_HOST`/`VERA_PORT` env vars
(Docker sets `0.0.0.0:5003`); GCP takes `--host`/`--port`/`--code-dir`/`--debug` flags.

## Testing

There are **no pytest unit tests**. Verification is end-to-end: run real CLI
commands against a live emulator and score pass/fail.

```bash
# AWS — terminal 1: uv run main.py   |   terminal 2:
cd emulators/aws-ec2/tests
uv run eval_emulator.py test.sh --endpoint http://localhost:5003 \
  --checkpoint eval_results.json --start-from 0
uv run analyze_results.py eval_results.json        # summarize pass rate
```

`eval_emulator.py` parses `test.sh` line-by-line (skipping comments), runs each
command via subprocess, and checkpoints results to JSON after every command
(`--start-from N` resumes). `test.sh` is regenerated from AWS CLI docs with
`print_commands_with_endpoint.py`. `eval_ls.py` runs the same suite against
LocalStack for comparison.

```bash
# GCP — terminal 1: uv run main.py   |   terminal 2:
cd emulators/google-compute
source .venv/bin/activate
bash tests/test.sh                                 # full-lifecycle gcloud compute suite
```

Terraform smoke tests live under each `tests/tf/<case>/`:

```bash
cd emulators/aws-ec2/tests/tf/00-simple-vpc
uv run terlocal init && uv run terlocal apply -auto-approve && uv run terlocal destroy -auto-approve
```

## Architecture: the generated 3-class-per-resource pattern

**Critical context:** the `emulator_core/services/*.py` modules are **machine
-generated** (a neurosymbolic program-synthesis pipeline produces one module per
cloud resource from API specs). They are large, repetitive, and not hand-written
— treat them as generated artifacts. The hand-written glue is `main.py`,
`emulator_core/state.py`, and `emulator_core/utils.py`.

Every resource module exports exactly **three classes**, discovered by name
suffix via reflection at startup:

- `<Resource>_Backend` — business logic; one public method per API action. Holds state via `EC2State.get()` / `GCPState.get()`.
- `<resource>_RequestParser` — converts the raw HTTP request into a normalized params dict (`parse_request(...)` dispatches to per-action parsers).
- `<resource>_ResponseSerializer` — converts the backend's result dict into the wire format (`serialize(action, result, req_id)`).

`main.py` builds the dispatch registry by reflecting over these suffixes
(`_Backend` / `_RequestParser` / `_ResponseSerializer`). A resource is only
registered if **all three** classes are present — missing ones are logged and
skipped. When adding/fixing a resource, keep all three in sync and keep the
class-name suffixes intact, or the resource silently won't load.

### Shared in-memory state (the singleton)

`emulator_core/state.py` defines a single `EC2State` / `GCPState` singleton
(`.get()` returns it; `.reset()` clears it for testing). It holds one `Dict`
per resource type (e.g. `state.vpcs`, `state.instances`, `state.networks`). Each
backend does `self.resources = self.state.<collection>` to alias the shared
store, so cross-resource lookups and **dependency validation work across
backends** — e.g. `Vpc_Backend.DeleteVpc` refuses deletion when child-ID lists
(`subnet_ids`, `instance_ids`, …) are non-empty, and create/delete methods
register/unregister themselves on their parent. When editing a backend, preserve
this parent/child bookkeeping.

### AWS dispatch (`aws-ec2/main.py`)

EC2 query protocol: single `POST /` endpoint. Routing key is the `Action`
form parameter, looked up in `ACTION_REGISTRY` (action name → backend method).
Backends return a plain dict; if it contains an `"Error"` key it's serialized as
an XML error (HTTP 400). On startup, `load_resources` also **seeds defaults**:
six regions + us-east-1 AZs, and ~150 common instance types (so `RunInstances`
validates `InstanceType`).

### GCP dispatch (`google-compute/main.py`)

REST protocol: routes are **data-driven** from `emulator_core/routes.json`
(method + path template like `projects/{project}/zones/{zone}/instances/{instance}`)
compiled to regexes. Several things are handled by interceptors in `main.py`
*before* the generated backends, and are important to know:

- **Operations cache** (`_OPERATIONS`): any mutating result that looks like a GCP Operation is cached; GET/`wait` on `/operations/<name>` is served from this cache, bypassing the generated Operation backends.
- **Machine types** and **image families** are served from static dicts in `main.py` (no service module).
- **gcloud body normalization**: gcloud sends flat JSON bodies (`{"name":…}`); the generated parsers expect PascalCase-wrapped bodies (`{"Instance": {…}}`). `_dispatch` wraps them, using `_BACKEND_TO_RESOURCE_TYPE` to map inflected backend names (e.g. `Addresse` → `Address`, `FirewallPolicie` → `FirewallPolicy`) to the resource-type key the parser expects.
- Startup seeds a `default` network, zone `us-central1-a`, and region `us-central1`.

Note the inflection quirk: GCP class/file names are singularized naively, so
plurals appear as `*Addresse`, `*Policie`, `*Proxie` in `services/` and in the
`_Backend` class names — match existing names rather than "correcting" them.

## Conventions when modifying code

- Edits to `emulator_core/services/*.py` should match the existing generated style of that module (e.g. AWS backends return dicts and use `create_error_response(code, message)` from `utils`; GCP backends return GCP-shaped dicts / Operation objects).
- Shared parsing/serialization helpers live in each emulator's `emulator_core/utils.py` (`get_scalar`, `get_indexed_list`, `parse_filters`, `apply_filters`, `parse_tags`, `str2bool`, `esc`, `create_error_response`, `serialize_error_response` for AWS; `serialize_gcp_error`, `get_error_http_code`, pagination/filter helpers for GCP). Reuse these rather than re-implementing.
- The two emulators share **no code** — they are deliberately independent. A fix in one does not propagate to the other.
- `warmups/` (AWS) holds scripts that bulk-load real-world data (e.g. `warmup_ami.py` replays `register-image` from a dumped `amis_100.json`) into a running emulator; they are not part of normal startup.
- Python 3.13+ and `uv` are required; dependencies are intentionally minimal (`flask`; GCP has an optional `sdk` extra for `google-cloud-compute`).
