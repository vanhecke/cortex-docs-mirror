# False positive management
> Learn how Cortex Cloud Posture Management reduces false positives with baselining, case grouping, and exceptions.
Applies to: CLOUD-PM
Other versions: XSIAM XDR CLOUD-RT `../../insights-and-tips-cortex-xsiam/detection-engineering-and-threat-intelligence/false-positive-management.md`
src: cortex-cloud-posture-management/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/false-positive-management

Cortex Cloud reduces false positives in two ways. Built-in mechanisms tune detections automatically, and an exception rule lets you suppress or allow specific activity.

### Built-in false-positive reduction

* **Behavioral baselining:** Analytics detectors learn normal behavior for each user, host, and network, and continue to adapt as your environment changes.
* **Grouping:** Related issues are grouped into a single case with their causality chain. Analysts review one story instead of many separate alerts. See [Case grouping](../../detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-grouping.md) and [What is Causality?](../../detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/what-is-causality.md).
* **Content updates:** Palo Alto Networks continuously tunes detection content and delivers it in content updates.

### Choose an exception mechanism

| Goal | Mechanism | Effect |
|---|---|---|
| Hide matching issues from cases, issue views, and search | **Issue exclusion** | Issues are suppressed. Logs are kept. Can be applied to historical issues. |

All endpoint exceptions are managed from **Settings** → **Exception Configuration**. For related issue exception and exclusion workflows, see [Create issue exceptions](../../configure-cortex-xsiam/customize-cases-and-issues/create-issue-exceptions.md) and [Exclude an issue](../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-investigation-actions/exclude-an-issue.md).
