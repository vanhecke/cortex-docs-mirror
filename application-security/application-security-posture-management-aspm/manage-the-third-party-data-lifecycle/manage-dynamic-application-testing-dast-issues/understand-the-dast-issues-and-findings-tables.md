---
description: Switch between DAST issues and raw DAST findings and read each table.
tags:
  - cortex-cloud
  - appsec
---

# Understand the DAST issues and findings tables

Navigate to **Modules > Application Security > Issues > Dynamic Application Testing**. From here, use the **Issues / Findings** tab at the top right to switch between DAST issues and DAST findings.

### Filters and widgets

The table and the widgets above it share one set of filters. Every filter you add, whether from the table or from a widget, narrows the scope of both the table rows and the widget counts accordingly.

The issues table opens with these filters applied:

* **Status** is **not Resolved**
* **Excluded** is **No**
* **Observation Time** is the **last 24 hours**

Cortex Cloud ingests Bright results as part of its periodic scan.

| **Widget**             | **Shows**                                                             | **Click to filter**                                                                                                    |
| ---------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Severity Breakdown** | Issues by severity                                                    | Open the menu of a severity in the legend, and select Filter in to keep only that severity or Filter out to exclude it |
| **SLA Status**         | Open issues by SLA status                                             | Click a bar to keep only issues with that SLA status                                                                   |
| **Insights**           | No insights are defined for DAST, so the widget shows its empty state | —                                                                                                                      |

For example, select **Filter in** on High in Severity Breakdown. The table lists only High issues, and SLA Status counts only High issues. To undo a widget selection, remove its filter from the table filter bar.

### Table columns

| **Column**         | **Meaning**                                                                                                                                                                            |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Severity           | Severity reported by Bright, mapped to Critical, High, Medium, or Low. Any other severity is recorded as Medium                                                                        |
| Name               | The weakness name reported by Bright                                                                                                                                                   |
| Urgency            | Cortex Cloud Urgency level                                                                                                                                                             |
| Asset Name         | Name of the asset the issue is attached to. When the finding matched no API endpoint asset, the host of the tested URL. The endpoint path appears under Assets in the issue side panel |
| Domain             | Host of the tested URL                                                                                                                                                                 |
| Path               | Path of the tested URL                                                                                                                                                                 |
| Method             | HTTP method of the request that proved the weakness                                                                                                                                    |
| CWE                | CWE identifier, when Bright reports one                                                                                                                                                |
| OWASP Category     | OWASP Top 10 category, derived from the CWE when Bright reports one                                                                                                                    |
| SLA                | Time remaining against the SLA target. Empty when no SLA is defined                                                                                                                    |
| Backlog Status     | Backlog state of the issue, for example Backlog                                                                                                                                        |
| AppSec Scan Source | Scan source of the issue                                                                                                                                                               |
| Status             | Resolution status of the issue, for example New                                                                                                                                        |
| Assignee           | User the issue is assigned to                                                                                                                                                          |
| Created            | When the issue was created                                                                                                                                                             |
| Scanner            | The scanner that reported the weakness. DAST issues show Bright                                                                                                                        |

Use the column selector to show or hide columns, for example **AppSec Policies** and **Observation Tim**e. The selector shows how many columns are displayed, for example 18 out of 56 selected.

You can filter on any column. To focus on one class of weakness, filter by **CWE** or **OWASP Category**.

### DAST findings

Use the **Findings** tab to see everything Cortex Cloud ingested from Bright, including results that no policy turned into an issue. Use it to confirm ingestion after you connect Bright, or to check what a new policy would match.

1. Navigate to **Modules > Application Security > Issues > Dynamic Application Testing**, and select the **Findings** tab.
2. Set **Observation Time** to a range that includes the latest Bright scan.
3. Select a finding to open its side panel, and review the ingested data. The table lists one row for each result ingested from Bright. The side panel shows the data Cortex Cloud ingested for the selected result:
   * The title **3rd-party security weakness found in runtime**, with the asset type **API Endpoint**
   * **Description**, **Impact**, **Assets** with a link to the **API endpoint**, and **Remediation**
   * The **Request** and **Response** sections, expanded with Full Request details and Full Response details
   * **Last Updated**, and **Findings Source**, which reads External Code Scanner

### DAST issues in Cases & Issues

DAST issues also appear in the main issues table, beside issues from every other source.

1. Navigate to **Cases & Issues > Issues**.
2. In the **Detection Method** column, DAST issues show the tag **DAST Scanner**. Their **Issue Domain** is **Posture**, and their **Category** is **CODE**.
3. To list only DAST issues, filter Detection Method on DAST Scanner.
