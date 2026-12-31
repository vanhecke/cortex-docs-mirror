# False positive management
> Learn how Cortex reduces false positives with baselining, case grouping, and exceptions.
Applies to: XSIAM XDR CLOUD-RT
Other versions: CLOUD-PM `../../insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/false-positive-management.md`
src: cortex-xsiam/insights-and-tips-cortex-xsiam/detection-engineering-and-threat-intelligence/false-positive-management, cortex-xdr/insights-and-tips-cortex-xdr/detection-engineering-and-threat-intelligence/false-positive-management, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/false-positive-management

Cortex reduces false positives in two ways. Built-in mechanisms tune detections automatically, and exception rules let you suppress or allow specific activity.

### Built-in false-positive reduction

[only XSIAM CLOUD-RT]

* **Behavioral baselining:** Analytics detectors learn normal behavior for each user, host, and network, and continue to adapt as your environment changes.
* **Grouping:** Related issues are grouped into a single case with their causality chain. Analysts review one story instead of many separate alerts. See [Case grouping](../../detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-grouping.md) and [What is Causality?](../../detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/what-is-causality.md).
* **Content updates:** Palo Alto Networks continuously tunes detection content and delivers it in content updates.

[/only]

[only XDR]

* **Behavioral baselining:** Analytics detectors learn normal behavior for each user, host, and network, and continue to adapt as your environment changes.
* **Grouping:** Related issues are grouped into a single case with their causality chain. Analysts review one story instead of many separate alerts. See Case grouping and What is Causality?.
* **Content updates:** Palo Alto Networks continuously tunes detection content and delivers it in content updates.

[/only]

### Choose an exception mechanism

| Goal | Mechanism | Effect |
|---|---|---|
| Hide matching issues from cases, issue views, and search | **Issue exclusion** | Issues are suppressed. Logs are kept. Can be applied to historical issues. |
| Stop a specific IOC or BIOC from matching | **IOC/BIOC exception** | Exclude by process hash, name, path, signer, user, or command line, for all rules or selected rules. Wildcards are supported. |
| Stop agent prevention for a trusted file or process | **Disable Prevention rule** | Skips prevention actions for selected modules. Issues can still be raised. |
| Temporarily bypass a process | **Disable Injection and Prevention rule** | Bypass for up to 48 hours |
| Allow-list by path, signer, or module-specific criteria | **Legacy agent exception** | Applies to selected profiles |
| Apply a fix from Palo Alto Networks Support | **Support exception rule** | Import the JSON file from Support |
| Allow or block a file everywhere | **Allow list or block list** (hash) | Overrides the verdict |

[only XSIAM CLOUD-RT]

All endpoint exceptions are managed from **Settings** → **Exception Configuration**. See [Exception configuration](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/exception-configuration.md), [Issue exclusions](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/issue-exclusions.md), and [Add an IOC or BIOC rule exception](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-an-ioc-or-bioc-rule-exception.md).

[/only]

[only XDR]

All endpoint exceptions are managed from **Settings** → **Exception Configuration**. See Exception configuration, Issue exclusions, and Add an IOC or BIOC rule exception.

[/only]

**Note:**
Choose the narrowest mechanism that solves the problem. An issue exclusion hides results but doesn't stop the agent from acting. A Disable Prevention rule stops the agent from blocking.
