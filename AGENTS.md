# Perfectum: agent guide

Perfectum is one demo of Demo Control. This repository is **independent**: it holds the whole demo (its stack, its
tests, its diagram) and names no other demo. Demo Control (the demo-control repository, next to this one) runs it.

## The contract

`demo.json` is the manifest of this demo. It follows the contract of Demo Control: read `AGENTS.md` of demo-control
(`$DEMO_CONTROL_DIR/AGENTS.md`, else `../demo-control/AGENTS.md`) before you change the manifest, the stack or `control/`. A setting that
every demo can have goes in a standard section of the manifest, never in `control/`. Every change ends with:

```
bin/env check perfectum        # done when it reports "contract ok"
```

## Where things live

| Path | What |
| --- | --- |
| `demo.json` | The manifest: environment, the Patient API seam, `perfectum-patient-api`, the Demo Patients, tests, resets, the commands of the Demo Apps, Perfecto, the pipeline |
| `compose.yml`, `gateway/`, `services/` | The stack of one environment: the nginx gateway, `perfectum-api`, Postgres |
| `virtual-services/` | The virtual service `perfectum-patient-api` (`build.py`) and the conformance suite |
| `tools/demo_apps.py` | The commands of the two Demo Apps (separate projects; their folders come from `control.local.properties` of demo-control) |
| `control/` | The diagram, the page module (the Apps page) and the server plug-in (the state of the Demo Apps) |
| `secrets.properties` | Gitignored: `PERFECTUM_API_VS_URL` |

The pipeline of this demo is `.github/workflows/perfectum-tests.yml` in demo-control.

## Rules of this demo

- Reset the Demo Patients in Demo Control (Tests → Test data), never inside a Perfecto scenario.
- The Perfecto scenarios open the tunnel address of the Web Demo App in step 1.
