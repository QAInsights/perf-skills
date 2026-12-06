# OctoPerf Reference

> Targets: OctoPerf SaaS (current)

OctoPerf is a cloud-based SaaS performance testing platform built on top of JMeter. It provides a professional UI for test design, cloud execution, and centralized result management.

---

## Key Capabilities

| Feature | Description |
|---|---|
| **JMeter import/export** | Import existing `.jmx` files; export OctoPerf designs as JMeter |
| **Visual scenario builder** | GUI for scripting without raw JMeter XML editing |
| **Cloud execution** | On-demand cloud load generators (AWS regions) |
| **Real-time dashboards** | Live metrics during test run |
| **Trend analysis** | Compare runs over time |
| **SLA alerts** | Email/Slack notifications on KPI breach |

---

## Workflow

1. **Import or Record** - upload existing JMX or use OctoPerf's HAR import (record browser -> export HAR -> import).
2. **Parameterize** - use OctoPerf variable extractors (JSON, Regexp, Header) in the GUI.
3. **Configure Load Profile** - ramp-up wizard or custom curve editor.
4. **Select Regions** - pick cloud injection regions (US-East, EU-West, APAC, etc.).
5. **Run and Monitor** - real-time dashboard with RPS, response time percentiles, error rate.
6. **Analyze** - use built-in report builder or export to CSV/JSON.

---

## JMX Import & Migration Gotchas

- **Custom plugins**: Standard JMeter Plugins Manager components work, but custom third-party JARs must be uploaded to the OctoPerf workspace before running.
- **CSV paths**: Replace local filesystem paths with OctoPerf CSV Variables uploaded to the project - local paths fail on cloud load generators.
- **JSR223 Groovy**: Supported natively, but avoid writing to local disk; use OctoPerf variables and listeners instead.
- **Disable heavy listeners**: Remove or disable View Results Tree before uploading - OctoPerf captures metrics via its own backend collector.

---

## CI/CD Execution & Threshold Gating

For CI/CD gating with automatic threshold failure, prefer the official **OctoPerf Maven plugin**, **Jenkins plugin**, or **GitHub Action** (with threshold/SLA failure enabled).

If orchestrating directly via the REST API, read the execution ID from `benchResultIds`, poll `/runtime/bench-results/{id}` with a bounded timeout, and gate on OctoPerf's analysis threshold-alarm API (since `BenchResult` does not carry an inline SLA count):

```bash
# 1. Start scenario (returns a BenchReport with benchResultIds[])
BENCH_RESULT_ID=$(curl -fsS -X POST "https://api.octoperf.com/runtime/scenarios/run/$SCENARIO_ID" \
  -H "Authorization: Bearer $OCTOPERF_API_KEY" \
  -H "Content-Type: application/json" | jq -er '.benchResultIds[0]') || exit 1

# 2. Poll runtime state with a bounded deadline (e.g., 60 * 15s = 15m)
STATE=""
for _ in $(seq 1 60); do
  STATE=$(curl -fsS "https://api.octoperf.com/runtime/bench-results/$BENCH_RESULT_ID" \
    -H "Authorization: Bearer $OCTOPERF_API_KEY" | jq -er '.state') || exit 1
  [[ "$STATE" == "FINISHED" || "$STATE" == "ABORTED" || "$STATE" == "ERROR" ]] && break
  sleep 15
done

# 3. Fail CI if the run did not finish cleanly (then check threshold alarms via CI plugin or analysis API)
[[ "$STATE" == "FINISHED" ]] || { echo "OctoPerf run ended in state: ${STATE:-TIMEOUT}"; exit 1; }
```

---

## OctoPerf-Specific Tips

- Use OctoPerf's **HAR importer** to quickly create scripts from browser recordings, then run its built-in **Auto-Correlation** rules to catch dynamic tokens.
- Leverage **Virtual User Groups** to model different user populations with independent pacing and regions.
- Store test plans in **Workspaces** with version history and shared CSV datasets.
- Always configure **SLA thresholds** on the scenario profile so CI gates and Slack/email alerts fire reliably.

> For anti-patterns, assertions, think time, and parameterization principles, see **Key Principles** in `SKILL.md`.
> For CI/CD integration details, see `../topics/test-execution.md`.
