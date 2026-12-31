# Case thresholds
> Learn how Cortex case thresholds control issue grouping and auto-resolved case reopening.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-thresholds, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/overview-of-cases/case-thresholds, cortex-cloud-posture-management/cases-and-issues/overview-of-cases/case-thresholds, cortex-cloud-runtime-security/cases-and-issues/overview-of-cases/case-thresholds, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-thresholds

To keep cases manageable, Cortex implements case grouping thresholds. When the case reaches a threshold, it stops accepting issues and groups subsequent related issues in a new case.

* 30 days have passed since case creation.
* 14 days have passed since the last issue was detected.
* A case reaches the 1,000 issue limit.

You can track the threshold status in the `Issues Grouping Status` field in the cases table.

### **Auto-resolved cases**

If a case is resolved with the status `Resolved - Auto Resolved`, Cortex reopens the case within a six-hour window if a matching issue occurs. The six-hour period is defined by the timestamp of the last issue that was grouped into the case. After the six-hour period, any new issues are linked to a new case for a new investigation.
