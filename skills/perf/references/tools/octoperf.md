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

## CI/CD API Execution & Gating

Trigger a scenario, poll until completion, and fail the build if SLA thresholds fail:

```bash
# 1. Start execution
BENCH_RESULT_ID=$(curl -s -X POST "https://api.octoperf.com/runtime/scenarios/run/$SCENARIO_ID" \
  -H "Authorization: Bearer $OCTOPERF_API_KEY" \
  -H "Content-Type: application/json" | jq -r '.benchResultId')

# 2. Poll status until FINISHED (or ABORTED/ERROR)
while true; do
  STATE=$(curl -s "https://api.octoperf.com/analysis/bench-results/$BENCH_RESULT_ID" \
    -H "Authorization: Bearer $OCTOPERF_API_KEY" | jq -r '.state')
  [[ "$STATE" == "FINISHED" || "$STATE" == "ABORTED" || "$STATE" == "ERROR" ]] && break
  sleep 15
done

# 3. Check SLA status (non-zero exit on SLA breach)
curl -s "https://api.octoperf.com/analysis/bench-results/$BENCH_RESULT_ID" \
  -H "Authorization: Bearer $OCTOPERF_API_KEY" | jq -e '.state == "FINISHED" and (.slasFailed // 0) == 0'
```

*(For native CI integrations without custom polling, use the official OctoPerf Maven plugin, Jenkins plugin, or GitHub Action.)*

---

## OctoPerf-Specific Tips

- Use OctoPerf's **HAR importer** to quickly create scripts from browser recordings, then run its built-in **Auto-Correlation** rules to catch dynamic tokens.
- Leverage **Virtual User Groups** to model different user populations with independent pacing and regions.
- Store test plans in **Workspaces** with version history and shared CSV datasets.
- Always configure **SLA thresholds** on the scenario profile so CI gates and Slack/email alerts fire reliably.

> For anti-patterns, assertions, think time, and parameterization principles, see **Key Principles** in `SKILL.md`.
> For CI/CD integration details, see `../topics/test-execution.md`.
