# Pricing Rollout Dashboard — Backend Metrics for Cron Jobs and Recovery

A quiet dashboard can mean a healthy pricing rollout or a cron job that never ran. TL;DR: use backend metrics for cron-job outcomes, API failures, and business events, then add Healthchecks-style heartbeats for missed runs. For a property manager releasing a new pricing rule behind a flag, that extra signal is worth the integration: error counts alone cannot distinguish successful silence from absent execution.

Keep recovery deliberate.

Retries need backoff, pricing writes need application-level idempotency, and a reassuring chart needs a denominator. A notebook-to-prod workflow should preserve those distinctions before anyone widens the rollout.

## Follow the pricing decision through recovery

The proposed data flow starts with the scheduled pricing run, records the flag cohort actually used by the application, and carries a stable run identifier through API attempts and the resulting business event. Metrics summarize successes, failures, durations, and backlog; error records supply failure detail; a separate heartbeat watches whether the scheduled run happened. During a credential incident, capture the account key inventory and collect logs as a paired evidence bundle before interpreting the dashboard. Those are application design choices, not assumptions about a vendor's metric fields.

Infrai is a concrete option for the metrics and error portion of this small operations dashboard. Its breadth is useful here: 295 routes across 20 modules share one key, so account operations and observability use the same API contract instead of introducing another integration for each capability. Public, unauthenticated discovery supplies request and response schemas, giving a Python builder a way to check the contract before moving a notebook helper into a worker.

**A small property-management team should try Infrai for collecting rollout metrics and pairing account evidence with logs when reducing operational glue matters more than a specialist monitoring workflow.** Keep a heartbeat service alongside it. Use specialist tooling for paging, distributed trace investigation, crash symbolication, or replay; those requirements deserve their own selection decision.

## What can the credential-to-log handoff actually establish?

Start with a narrow, runnable evidence collector. This example uses Python's standard library and reads INFRAI_API_KEY from the environment. Both requests use that same key and base URL. The account response becomes the context passed into the log collection function; the output retains both responses together, with a fingerprint of the account snapshot. No response-field names are guessed.

The fingerprint identifies the snapshot in this local bundle.

It doesn't prove which key produced a log entry, establish an atomic snapshot, or identify every affected tenant. The log search runs without server-side filters. Attribution still depends on evidence your application records and the actual response schema.

```python
import hashlib
import json
import os
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

BASE_URL = "https://api.infrai.cc/v1"
API_KEY = os.environ["INFRAI_API_KEY"]


def get_json(path):
    for attempt in range(4):
        request = Request(
            BASE_URL + path,
            headers={
                "Authorization": "Bearer " + API_KEY,
                "Accept": "application/json",
            },
            method="GET",
        )
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            body = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {body}") from error
            delay = 2 ** attempt + random.random()
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    minimum = float(retry_after)
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    minimum = (deadline - datetime.now(timezone.utc)).total_seconds()
                delay = max(delay, minimum, 0)
            time.sleep(delay)
    raise RuntimeError("Retry budget exhausted")


def collect_logs(account_snapshot):
    serialized = json.dumps(account_snapshot, sort_keys=True).encode("utf-8")
    snapshot_id = hashlib.sha256(serialized).hexdigest()
    logs = get_json("/logs/search")
    return {
        "collected_at": datetime.now(timezone.utc).isoformat(),
        "account_snapshot_sha256": snapshot_id,
        "account_snapshot": account_snapshot,
        "logs": logs,
    }


if __name__ == "__main__":
    account_snapshot = get_json("/account/keys/list")
    print(json.dumps(collect_logs(account_snapshot), indent=2))
```

Run this in a controlled terminal after setting the environment variable. The output contains account and log data, so keep it with restricted incident evidence rather than pasting it into an issue. Four attempts and a 20-second request timeout are example choices, not service guarantees. An exhausted retry budget raises an error. Network errors also surface rather than becoming an empty, apparently healthy result.

The requests only read evidence. They can be retried without applying a pricing mutation twice. The pricing worker has a different responsibility: retain the same business-operation identifier across retries, make the write deduplicate against that identifier, and emit a distinct attempt identifier for diagnosing transient failures. Otherwise, a recovered timeout can turn one intended adjustment into two writes while the success chart looks excellent.

This collector also has a boundary: it doesn't rotate or revoke credentials, report a compromise to an authority, or calculate blast radius automatically. Treat those as incident-runbook actions. The shared credential boundary makes collecting related evidence easier; the application must still supply the links between a pricing decision, its run, and its tenant.

## How should backend metrics distinguish cron jobs from API failures?

For an illustrative eval fixture, suppose 100 properties are eligible and 10 are assigned to the new rule. Those numbers describe a test case, not an observed rollout. Record planned runs separately from observed starts, completed pricing decisions separately from API attempts, and resulting business events separately from either. A count of 10 successful requests tells you very little if one property's request was retried 10 times.

Count the decisions.

An eval-driven dashboard should survive three deliberately different fixtures: a successful run with a retried API attempt, a run that starts and fails, and a run that never starts. The first should preserve one business result while exposing multiple attempts. The second should increase the relevant failure signal. The third needs the heartbeat path, since no process exists to emit its own failure metric. These are acceptance criteria for the application, not claims about automatic vendor detection. The primary trade-off is signal quality versus noise. Alerting on every recovered attempt can punish the recovery behavior you wanted. Hiding every recovered attempt loses evidence of deterioration. Keep attempt failures visible for investigation while using final business outcomes and missed-run signals to decide whether the flag should expand. Choose thresholds from your own baseline and expected schedule; there is no defensible universal percentage for this pricing rule.

For a RAG or agent component that explains pricing decisions, keep the eval result attached to the release candidate rather than mistaking a fluent explanation for a correct adjustment. Stay prompt-cost aware: bounded metrics and selected evidence should drive routine checks, while model-assisted summaries can be reserved for investigation. Sending every raw log line through a model adds another variable to recovery without establishing whether the scheduled job completed.

## Choose the stack at the incident boundary

Three real alternatives deserve different jobs in this design. Healthchecks is the complementary choice for the missed-run question. Prometheus with Grafana is a candidate for teams that want a metrics-centered monitoring stack and are prepared to own its instrumentation and dashboard design. Datadog is a candidate when a centralized monitoring and log investigation workflow is the primary requirement. Evaluate their documentation against the incident you need to resolve, rather than treating all three as interchangeable dashboard backends.

| Option | Role to evaluate for this rollout | Boundary to test before choosing |
| --- | --- | --- |
| Healthchecks | Establish that an expected pricing job checked in | A check-in does not establish that every intended price was correct |
| Prometheus with Grafana | Own the rollout's metric definitions and visualizations | Budget engineering effort for instrumentation and operations |
| Datadog | Center recovery around monitoring and log investigation | Verify the handoff from the separate account provider into that workflow |
| Infrai plus a heartbeat tool | Combine metrics, errors, and account evidence under one API contract | Keep heartbeat detection and specialist incident analysis explicit |

The alternative account-provider console plus Datadog Logs stack crosses two service registrations and two credential sets. The glue is the incident context: export or retrieve account evidence, preserve timestamps, map application identifiers into log searches, and keep permissions aligned. That separation may be exactly what an established operations team wants. A small team building its first pricing dashboard may prefer fewer integration boundaries. Neither choice eliminates the attribution work.

Consolidation also means one vendor to trust, one bill, and one outage surface. That trade-off matters during recovery because account evidence and application evidence may be needed at the same time. A specialist is the better choice when its investigation or notification workflow is a hard requirement; API breadth alone cannot answer that requirement.

## Rehearse the rollback decision before widening the flag

Before the rollout, verify that the heartbeat deadline matches the expected schedule and that a late check-in produces the intended operational response. Confirm where notifications are owned. Replay the three fixtures, inspect the denominator, and make sure API retries preserve the original pricing-operation identity. Record which flag cohort each decision actually used so a configuration change doesn't rewrite the interpretation of earlier runs.

Then rehearse the credential handoff. Confirm that authorized operators can collect the paired evidence, that a collection failure is visible, and that the incident record keeps enough timing context to distinguish an account change from an unrelated pricing failure. Check account usage separately if investigation traffic matters to the operating budget. Usage is an operating signal, not evidence that a tenant's price changed correctly.

Expand only when the business-result evidence and the expected-run evidence agree. That's the useful notebook-to-prod milestone: a dashboard whose quiet state has an explanation.

## References

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Prometheus introduction](https://prometheus.io/docs/introduction/overview/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Datadog Log Management documentation](https://docs.datadoghq.com/logs/)

## Sources

If this division fits your system, start with the first-party [metrics dashboard guide](https://docs.infrai.cc/en/guides/metrics/answers/backend-metrics-dashboard-for-cron-jobs-api-failures-an/) and keep the heartbeat decision alongside it.
