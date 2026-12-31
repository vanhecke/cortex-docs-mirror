# Case lifecycle and grouping
> Understand Cortex case grouping and lifecycle stages, from signal investigation through resolution.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/insights-and-tips-cortex-xsiam/investigation-and-case-management/case-lifecycle-and-grouping, cortex-xdr/insights-and-tips-cortex-xdr/investigation-and-case-management/case-lifecycle-and-grouping, cortex-cloud-posture-management/insights-and-tips-cortex-cloud/investigation-and-case-management/case-lifecycle-and-grouping, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/investigation-and-case-management/case-lifecycle-and-grouping, cortex-agentix/insights-and-tips-cortex-agentix/investigation-and-case-management/case-lifecycle-and-grouping

### From signals to cases

[only XSIAM CLOUD-PM CLOUD-RT]

1. **Ingest and stitch:** Data from endpoints, firewalls, identity providers, and cloud sources is normalized, and related activity is stitched into causality chains. See [What is Causality?](../../detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/what-is-causality.md).
2. **Detect:** Detections raise **issues**.
3. **Group:** Related issues are grouped into a **case** using shared artifacts, matching attributes, or related entities. If there's no match, a new case is created. See [Case grouping](../../detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-grouping.md).

[/only]

[only XDR]

1. **Ingest and stitch:** Data from endpoints, firewalls, identity providers, and cloud sources is normalized, and related activity is stitched into causality chains. See What is Causality?.
2. **Detect:** Detections raise **issues**.
3. **Group:** Related issues are grouped into a **case** using shared artifacts, matching attributes, or related entities. If there's no match, a new case is created. See Case grouping.

[/only]

[only AGENTIX]

1. **Ingest and stitch:** Data from cloud environments and SaaS platforms is normalized, and related activity is enriched and correlated across domains.
2. **Detect:** Detections raise **issues**.
3. **Group:** Related issues are grouped into a **case** using shared artifacts, matching attributes, or related entities. If there's no match, a new case is created. See [Case grouping](../../detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-grouping.md).

[/only]

### Lifecycle

[only XSIAM]

| Stage | What happens |
|---|---|
| New | A case is created from grouped issues and enriched with threat intelligence and asset context. |
| Triage | Severity and scoring help prioritize. Playbooks can run automatically. Autonomous playbooks, playbooks, or Agentic Response can run automatically. |
| Investigate and contain | Analysts review the timeline, causality, and evidence, and take response actions, manually or through playbooks. Use the Case Investigation agent for summaries and guidance |
| Resolve | The case is closed with a resolution reason, manually or automatically. |

See [Case lifecycle](../../detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-lifecycle.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| Stage | What happens |
|---|---|
| New | A case is created from grouped issues and enriched with threat intelligence and asset context. |
| Triage | Severity and scoring help prioritize. Playbooks can run automatically. |
| Investigate and contain | Analysts review the timeline, causality, and evidence, and take response actions, manually or through playbooks. |
| Resolve | The case is closed with a resolution reason, manually or automatically. |

[/only]

[only XDR]

See Case lifecycle.

[/only]

[only AGENTIX]

| Stage | What happens |
|---|---|
| New | A case is created from grouped issues and enriched with threat intelligence and asset context. |
| Triage | Severity and scoring help prioritize. Playbooks or Agentic Response can run automatically. |
| Investigate and contain | Analysts review the timeline, causality, and evidence, and take response actions, manually or through playbooks. Use the Case Investigation agent for summaries and guidance. |
| Resolve | The case is closed with a resolution reason, manually or automatically. |

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

See [Case lifecycle](../../detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-lifecycle.md).

[/only]

### History and knowledge retention

[only XSIAM]

* Search past cases and issues to find similar activity, and use playbooks to compare a new case with previous verdicts.
* The case War Room and timeline keep the full record of actions, notes, and evidence. Retention follows the default retention period for cases and issues.
* Click **Ask AI** next to an entity to start an agent with that context.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

* Search past cases and issues to find similar activity, and use playbooks to compare a new case with previous verdicts.
* The case War Room and timeline keep the full record of actions, notes, and evidence. Retention follows the default retention period for cases and issues.

[/only]

### Reporting

Issue and case notifications can be forwarded by email, Slack, syslog, and other destinations, and synchronized with ticketing systems through Marketplace integrations. You can also schedule reports from dashboards.
