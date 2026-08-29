# Telemetry Blackout Reconfirmation — 2026-08-29

**Tracks:** [Issue #5 — [SRE] Zero telemetry ingestion: pipeline 94dc45ab-6b85-4a11-951a-b637ca2798ac / kubernetes-1 tag](https://github.com/burakkantarci/f1-pitwall/issues/5)

## Status

| Field | Value |
|-------|-------|
| Pipeline/Conf ID | `94dc45ab-6b85-4a11-951a-b637ca2798ac` |
| `ed.tag` | `kubernetes-1` |
| Connector | `kubernetes-all_1778155556070` (type: `kubernetes-all`) |
| Blackout duration | **114+ days** (config deployed 2026-05-07) |
| Issue #5 state | Open, **no assignee**, labels: P1, bug, help wanted, needs-owner, triaged, stale |
| Duplicates consolidated | #7, #8, #10, #11, #12 — all closed into #5 |
| Stale PRs | #21, #23, #25 (unreviewed reconfirmation docs) |

## 2026-08-29 Live Reconfirmation

Queried Edge Delta telemetry for `ed.conf.id:"94dc45ab-6b85-4a11-951a-b637ca2798ac"`:

- **Last 24 hours:** zero logs, events, metrics, patterns, and traces.
- **Last 7 days:** zero logs, events, metrics, patterns, and traces.
- **Facets:** `ed.tag` and `ed.conf.id` returned zero values in the log index.
- **Pipeline configuration:** valid, last updated 2026-05-07.

**Conclusion:** Complete telemetry blackout persists. No data has been ingested from this pipeline since at least 2026-05-07 (114+ days).

## Next Actions (Required)

- [ ] 1. **Assign an owner to issue #5** — 87 days unowned at P1 severity.
- [ ] 2. Verify Edge Delta agent DaemonSet/Deployment exists on the target cluster.
- [ ] 3. Inspect agent pod logs for crash loops, auth failures, or config-fetch errors.
- [ ] 4. Validate API key and conf ID binding match pipeline `94dc45ab-6b85-4a11-951a-b637ca2798ac`.
- [ ] 5. Confirm outbound HTTPS/443 network policy allows traffic to Edge Delta ingest endpoints.
- [ ] 6. If the agent is absent, deploy it with the correct conf ID and tag `kubernetes-1`.
- [ ] 7. Close or merge stale reconfirmation PRs #21, #23, #25 (no value without review).

## Escalation

This P1 issue has been unowned for 87 days. Immediate owner assignment is required. The blackout affects all observability for the `kubernetes-1` tagged infrastructure monitored by this pipeline.
