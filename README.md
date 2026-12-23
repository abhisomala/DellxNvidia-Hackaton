# GuardRail

**Accessibility auditing, proposed remediation and independent verification**

**Dell × NVIDIA Hackathon · September 2026 · Finalist**

A hackathon prototype for finding web accessibility issues, generating candidate fixes and collecting evidence of whether the fixes pass verification. The project connects automated scanning, a local vision/model workflow, patch validation and an audit dashboard.

[Demo runbook](DEMO.md) · [Pipeline](pipeline/) · [Dashboard](dashboard/) · [Audit reporting](audit-report/)

## How it works

```mermaid
flowchart LR
  A[Scan] --> B[Record baseline]
  B --> C[Vision audit]
  C --> D[Propose patch]
  D --> E[Verify]
  E --> F[Record results]
  F --> G[Audit report]
```

The demo pipeline records scan and patch IDs, baseline and verification artifacts, and a gate verdict. The monitored dashboard reads the same underlying scan records.

### Verification gates

| Gate | Evidence |
| --- | --- |
| Patch scope | Bounded diff size |
| Syntax | Static page syntax validation; build gate marked not applicable |
| Accessibility | axe-core and keyboard rescan |
| Functionality | Independent interaction checks |
| Review | Local model reviewer verdict |
| Visual | Before/after capture and regression checks |

Unavailable checks are not counted as passing. See the [demo runbook](DEMO.md) for the exact gate policy.

## Engineering components

| Component | Path |
| --- | --- |
| Browser accessibility scanning | [scripts/](scripts/) |
| Pipeline, model proposals and gates | [pipeline/](pipeline/) |
| Local vision model configuration | [vision/](vision/) |
| MongoDB persistence | [db/](db/) |
| Remediation and integrity checks | [remediation/](remediation/), [integrity-check/](integrity-check/) |
| Dashboard and report generation | [dashboard/](dashboard/), [audit-report/](audit-report/) |

## Run locally

The [demo runbook](DEMO.md) documents the original hackathon environment, dependencies, model setup, database health checks, pipeline and recovery steps. Its machine-specific paths may need adaptation.

## Local dashboard

Install the scanner's MongoDB dependency once:

```sh
python3 -m pip install -r db/requirements.txt
```

Then start the dashboard with one command:

```sh
python3 dashboard_server.py
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173). The server reads
`MONGODB_URI` and `MONGODB_DATABASE` through `db/mongo_store.py`; it does not
send MongoDB credentials or scan data to the browser. If the local database is
unavailable or contains no scans, the dashboard intentionally shows that state
instead of sample records.

Starting the server also starts the independent local watcher. It invokes the
repository's real axe scanner on `demo/index.html` every 60 seconds by default
and records `trigger_source: "automatic"` on its `audit_log` scan events.
Override the interval or target with `GUARDRAIL_WATCH_INTERVAL_SECONDS` and
`GUARDRAIL_WATCH_TARGET`. The dashboard's **Scan Now** control invokes the
same pipeline with `trigger_source: "manual"`; it does not replace monitoring.


## Scope

This is a prototype, not a guarantee of accessibility compliance. Automated checks complement, rather than replace, assistive-technology testing and human evaluation. Review proposed patches before applying them to a real application. The demo documentation distinguishes verified stages from prototype behavior and describes the required environment.
