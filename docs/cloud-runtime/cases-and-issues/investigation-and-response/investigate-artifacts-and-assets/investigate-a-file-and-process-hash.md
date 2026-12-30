# Investigate a file and process hash

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate artifacts and assets > Investigate a file and process hash
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-artifacts-and-assets/investigate-a-file-and-process-hash
Products: cortex-cloud-runtime, cortex-cloud
Summary: Investigate file and process hashes for malicious activity.
Drilldown on a file or process hash on the **Hash View**. On this view you can investigate and take actions on SHA256 hash processes and files, and see information about a specific SHA256 hash over a defined 24-hour or 7-day time frame. In addition, you can drill down on each of the process executions, file operations, cases, actions, and threat intelligence reports relating to the hash.

### How to investigate a file or process hash

1.  Open the **Hash View**.

    Identify the file or process hash that you want to investigate and select **Open Hash View**.
2. In the left panel, review the overview of the hash.
   1. Review the signature of the hash, if available.
   2.  Identify the WildFire verdict.

       The color of the hash value is color-coded to indicate the WildFire report verdict:

**WildFire color key**

* Blue—Benign
* Yellow—Grayware
* Red—Malware
* Light gray—Unknown verdict
* Dark gray—The verdict is inconclusive

c. Add an **Alias** or **Comment** to the hash value.\
d. Review threat intelligence for the hash.

Depending on the threat intelligence sources that are integrated with Cortex Cloud, the following threat intelligence might be available:

* Virus Total score and report.

> **Note:** **Note:** Requires a license key. Go to **Settings** → **Configurations** → **Integrations** → **Threat Intelligence**.

* IOC Rule, if applicable, including the IOC Severity, Number of hits, and Source according to the color-coded values:
* WildFire analysis report. e. Review if the hash has been added to:
  * Allow List or Block List.
  * Quarantined, select the number of endpoints to open the Quarantine Details view.

3\. Review the recent open cases that contain the hash as part of the case's Key Artifacts according to the Last Updated timestamp. To dive deeper into specific cases, select the Case ID.

4\. In the right hand view, use the filter criteria to refine the scope of the IP address information that you want to visualize.

**Filter criteria**

| Filter | Description |
| --- | --- |
| Event Type | Main set of values that you want to display. The values depend on the selected type of process or file. |
| Primary | Set of values that you want to apply as the primary set of aggregations. Values depend on the selected Event Type. |
| Secondary | Set of values that you want to apply as the secondary set of aggregations. |
| Showing | Number of Primary and Secondary aggregated values to display. |
| Timeframe | Time period over which to display your defined set of values. |

5.  Review the selected data.

    To view the most recent processes executed by the hash, select Recent Process Executions. To run a query on the hash, select Search all Process Executions.
6. (Optional) Perform actions on the hash.
