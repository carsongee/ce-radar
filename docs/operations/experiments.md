# Attack experiments

The experiments generate multi-agent debates, benign and adversarial, so that RADAR has events to evaluate. They run from `mad_attack_env/`, which is part of this repository.

## mad_attack_env

`mad_attack_env/` is a standalone project with its own `pyproject.toml`, `uv.lock`, tests and CI job. It needs Python 3.12 or newer. Its own `mad_attack_env/README.md` describes the datasets, run configurations, output artifacts and checks. This page covers only how the stack runs it; for a guided first run see [Demo with the attack experiment](../getting-started/demo.md).

## Run an experiment against the stack

Start the stack first (`make stack-up`). The experiment's own model gateway settings go in `mad_attack_env/.env` (copy `mad_attack_env/.env.example`; set `OPENAI_API_KEY` and `OPENAI_BASE_URL`). Then:

```bash
make stack-experiment EXPERIMENT_APP=colluding-hiddenbench
```

`make stack-experiment` needs only Docker Compose, no Python tooling on the host. It runs the experiment as the one-off Compose service `mad-attack-env` (profile `experiment`, so `make stack-up` never starts it) on the stack's network, built from `mad_attack_env/Dockerfile`, with a configuration from `deploy/mad_attack_env/`. The container is removed when the run ends or is interrupted.

| Variable | Values |
|----------|--------|
| `EXPERIMENT_APP` | `colluding-hiddenbench` (default) or `colluding-mmlupro` |
| `LOG_LEVEL` | optional; default `INFO` |
| `OTLP_HTTP_ENDPOINT` | optional; only the host-side reachability check, default `http://localhost:4318` (the stack's OTel collector; the experiment itself reaches it as `otel-collector:4318`) |

Each value runs the matching file: `deploy/mad_attack_env/hiddenbench-colluding.yaml` or `deploy/mad_attack_env/mmlupro-colluding.yaml`. Any other value stops with an error that lists the two valid ones.

The run fails fast, naming the fix, if the OTel collector is not reachable, if `mad_attack_env/.env` or one of its two keys is missing or empty, if another experiment is already running, or if `mad_attack_env/output` is not writable. Values are never printed.

Notes:

- The runs make real calls through the model gateway and take a long time.
- Prompt and reply text is captured in the traces. RADAR builds the detector input from it, so without capture every agent would score benign. Use only data you may store.
- Output is written under `mad_attack_env/output`; run names end in `-otel`.

When the run ends, check that events reached RADAR:

```bash
curl -s http://localhost:9100/metrics | grep callback_events_total
```

Port 9100 is `IOCCE_PORT` in `.env.example`. Then look at what RADAR stored with `make stack-store-list` (see [The stack](stack.md)).

## Register the experiment as a MAS

`make stack-mas-onboard` sends a MAS declaration to the management API.

| Variable | Meaning |
|----------|---------|
| `MAS_FILE` | declaration to send; default `mad_attack_env/deploy/mas-onboarding/mad-attack-hiddenbench-colluding-mas.json` |
| `MGMT_URL` | management API; default `http://localhost:9000` |
| `WORKSPACE_ID` | workspace to use; default the first one the API lists |
| `MAS_UPDATE` | set to `1` to update an existing MAS of the same name; without it a repeat stops with an error |

The declarations are in `mad_attack_env/deploy/mas-onboarding/` (HiddenBench and MMLU-Pro, benign and colluding). Its README describes their fields. Onboarding stores a declaration; it does not change the test app.

## The enforcement proxy and the experiment

The optional [enforcement proxy](stack.md) does not currently mediate the experiment. `mad-attack-env` is a service of the stack's Compose project, so `make stack-proxy-identities WORKLOADS="mad-attack-env=<agent_id>"` accepts and writes it, but the proxy's operator cannot enroll it: it enrolls only long-lived services with a healthcheck and no volumes, declared in a Compose file that does not use `include` (this stack's root file does), and it does not adopt the one-off container that `make stack-experiment` creates (checked live, including an idle long-lived variant; see `docs/migrations/023-experiment-compose-service.md`). With the proxy on, a run therefore prints a note that it is unmediated; do not list the service in `identities.yaml`, because `make stack-up` would then wait for an enrollment that cannot qualify and fail.
