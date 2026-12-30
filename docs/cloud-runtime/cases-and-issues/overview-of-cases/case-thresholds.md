# Case thresholds

Path: Cortex Cloud Runtime Security > Cases and issues > Overview of cases > Case thresholds
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/overview-of-cases/case-thresholds
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-thresholds
Applies to: Cortex Cloud, Cortex AgentiX
Products: cortex-cloud-runtime, cortex-cloud
Summary: Configure thresholds that determine when Cortex Cloud creates or updates cases.

To keep cases manageable, Cortex Cloud implements case grouping thresholds. When the case reaches a threshold, it stops accepting issues and groups subsequent related issues in a new case.

* 30 days have passed since case creation.
* 14 days have passed since the last issue was detected.
* A case reaches the 1,000 issue limit.

You can track the threshold status in the `Issues Grouping Status` field in the cases table.

**Auto-resolved cases**

If a case is resolved with the status `Resolved - Auto Resolved`, Cortex Cloud reopens the case within a six-hour window if a matching issue occurs. The six-hour period is defined by the timestamp of the last issue that was grouped into the case. After the six-hour period, any new issues are linked to a new case for a new investigation.
