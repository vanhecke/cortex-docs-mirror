# Attack Surface Testing Scan Now

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Attack surface management > Attack Surface Management detections > Attack Surface Testing > Attack Surface Testing Scan Now
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/attack-surface-management/attack-surface-management-detections/attack-surface-testing/ast-scan-now
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/attack-surface-management/attack-surface-management-detections/attack-surface-testing/ast-scan-now
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Trigger on-demand AST rescans from issues to verify vulnerabilities and automatically update issue status.

The Attack Surface Testing (AST) Scan Now feature (also called AST rescan) enables you to trigger immediate Attack Surface Testing (AST) rescans directly from issues that were originally triggered by positive AST results. Instead of waiting for the next scheduled scan cycle, you can verify whether a detected vulnerability is still present right when you need the answer. This is useful after you've applied a remediation and want to confirm the fix, or when you need up-to-date evidence before making a triage decision.

Key capabilities of AST Scan Now include the following:

* **Rapid Results:** Once you click the rescan button, you can expect the AST results to appear within 15 minutes. Cortex XSIAM displays indicators to notify you when these results are available.
* **Automated Issue Resolution**: To streamline your workflow, the system will automatically close the issue if the rescan confirms a negative result (meaning the vulnerability is no longer present) or if it returns two consecutive inconclusive results.
* **Audit Logs for Full Traceability**: All rescan activity is recorded in the audit log for accountability and compliance.

### Prerequisites for AST Scan Now

Before the **Rescan Now** button is available on an issue, the following conditions must be met:

* The attack surface rule associated with the issue must be enabled.
* The attack surface test for the issue must be enabled.
* The service must be included in the target selection for the attack surface test.
* There is no rescan already in progress for the same attack surface test and service. Only one rescan can run at a time per test-service combination.
* You must have a role that includes Vulnerability Testing view/edit permission.

If any of these conditions are not met, the **Rescan Now** button will be unavailable or will trigger a “Scan is already in progress” message.

### Initiate an AST rescan

Perform the following steps to initiate an attack surface test rescan from an issue.

1. In XSIAM, navigate to **Modules** **> Attack Surface > Attack Surface Issues** and click on the AST issue you want to rescan.\
   You can narrow the list to AST issues by filtering on **Finding Sources = Cortex Attack Surface Testing**.
2. Click the more options icon on the top right of the issue details card, and select **Rescan Now**.

The system submits an immediate rescan request for the attack surface test and service tied to this issue. The updated scan result will display in the Overview tab of the issue details card in the **Attack Surface Testing** and **Attack Surface Test History** sections.

If you click the **Rescan Now** button while a rescan is running, the system displays a message indicating a scan is already in progress. The system will display a notification indicating when the rescan is complete.

### View AST rescan history for an issue

The **Overview** tab of an issue details card provides information about AST scans and rescans.

1. Navigate to **Modules** **> Attack Surface > Attack Surface Issues** and click on an AST issue.
2. Select the **Overview** tab and scroll down to find the following sections:

* **Attack Surface Testing**: Provides the scan result and the date and time of the most recent scan.
* **Attack Surface Test History:** Displays a list of all attack surface test results for this issue, including results from on-demand rescans.

### View all AST rescans

The **Rescans** page displays the status, results, and other details of all AST rescans.

To access the **Rescans** page, go to **Modules > Attack Surface > Attack Surface Tests** and select the **Rescans** tab.

### AST rescan results and automatic actions

When a rescan completes, one of three outcomes occurs. The system automatically updates the issue based on the result:

| Scan result | What it means | Automatic issue action |
| --- | --- | --- |
| Confirmed Negative | The vulnerability is no longer detected | The issue is automatically resolved with the comment "Resolution status updated by AST Scan Now - vulnerability no longer observed" |
| Confirmed Positive | The vulnerability is still present | The issue is automatically reopened with the comment "Issue reopened by AST Scan Now - vulnerability confirmed" |
| Inconclusive | The scan could not determine the vulnerability status | No change is made to the issue |

If you have manually resolved an issue with a terminal resolution, such as resolved as false positive or resolved as duplicate, the rescan result will not override your decision. The system respects manual analyst resolutions and will not reopen or change issues that you have intentionally closed.

### AST Scan Now timeout and error handling

If a rescan takes too long to complete, the system marks it as timed out. When this happens:

* You receive a failure notification (the notification reports the rescan as "failed").
* The issue remains unchanged. No automatic resolution or reopening occurs.
* You can initiate a new rescan after the timed-out scan is cleared.
