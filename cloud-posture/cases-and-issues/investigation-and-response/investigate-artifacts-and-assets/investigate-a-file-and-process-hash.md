---
description: Investigate a file or process hash.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Investigate a file and process hash

Drilldown on a file or process hash on the **Hash View**. On this view you can investigate and take actions on SHA256 hash processes and files, and see information about a specific SHA256 hash over a defined 24-hour or 7-day time frame. In addition, you can drill down on each of the process executions, file operations, cases, actions, and threat intelligence reports relating to the hash.

### How to investigate a file or process hash

1.  Open the **Hash View**.

    Identify the file or process hash that you want to investigate and select **Open Hash View**.
2. In the left panel, review the overview of the hash.
   1. Review the signature of the hash, if available.
   2.  Identify the WildFire verdict.

       The color of the hash value is color-coded to indicate the WildFire report verdict:<br>
   3. Add an **Alias** or **Comment** to the hash value.
   4.  Review threat intelligence for the hash.

       Depending on the threat intelligence sources that are integrated with Cortex Cloud, the following threat intelligence might be available:

       * Virus Total score and report.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note:</strong> Requires a license key. Go to <strong>Settings</strong> → <strong>Configurations</strong> → <strong>Integrations</strong> → <strong>Threat Intelligence</strong>.</p></div>

       * IOC Rule, if applicable, including the IOC Severity, Number of hits, and Source according to the color-coded values:
       * WildFire analysis report.
   5. Review if the hash has been added to:
      * Allow List or Block List.
      * Quarantined, select the number of endpoints to open the Quarantine Details view.
3. Review the recent open cases that contain the hash as part of the case's Key Artifacts according to the Last Updated timestamp. To dive deeper into specific cases, select the Case ID.
4. In the right hand view, use the filter criteria to refine the scope of the IP address information that you want to visualize.
5.  Review the selected data.

    To view the most recent processes executed by the hash, select Recent Process Executions. To run a query on the hash, select Search all Process Executions.
6. (Optional) Perform actions on the hash.
