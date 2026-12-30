# False positive management

Path: Cortex Cloud Posture Management > Insights & tips - Cortex Cloud > Detection engineering and threat intelligence > False positive management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/false-positive-management
Products: cortex-cloud-posture, cortex-cloud
Summary: Learn how Cortex Cloud Posture Management reduces false positives with baselining, case grouping, and exceptions.
Cortex Cloud reduces false positives in two ways. Built-in mechanisms tune detections automatically, and an exception rule lets you suppress or allow specific activity.

### Built-in false-positive reduction

* **Behavioral baselining:** Analytics detectors learn normal behavior for each user, host, and network, and continue to adapt as your environment changes.
* **Grouping:** Related issues are grouped into a single case with their causality chain. Analysts review one story instead of many separate alerts. See [Case grouping](../../cases-and-issues/case-concepts/case-grouping.md) and [What is Causality?](../../cases-and-issues/case-concepts/what-is-causality.md).
* **Content updates:** Palo Alto Networks continuously tunes detection content and delivers it in content updates.

### Choose an exception mechanism

| Goal | Mechanism | Effect |
| --- | --- | --- |
| Hide matching issues from cases, issue views, and search | **Issue exclusion** | Issues are suppressed. Logs are kept. Can be applied to historical issues. |

All endpoint exceptions are managed from **Settings** → **Exception Configuration**. For related issue exception and exclusion workflows, see [Create issue exceptions](../../cases-and-issues/customize-cases-and-issues/create-issue-exceptions.md) and [Exclude an issue](../../cases-and-issues/investigation-and-response/investigate-issues/issue-investigation-actions/exclude-an-issue.md).
