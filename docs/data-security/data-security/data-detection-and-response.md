# Data Detection and Response

Path: Cortex Data Security Documentation > Data Security > Data Detection and Response
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/data-security/data-detection-and-response
Products: cortex-data-security
Data Detection and Response (DDR) detects and responds to threats against your data. It uses behavioral baselining and anomaly detection on top of data classification, ensuring each alert includes context about what was accessed, its sensitivity, and the data owner.

DDR baselines normal behavior for human and non-human identities and detects deviations across cloud, SaaS, and AI infrastructure. You can then respond to confirmed threats—for example, by revoking access, or escalating to the SOC.

## How DDR detections work

DDR detections are driven by specialized analytics rules focused on data risks, such as mass downloads, risky data sharing, and ransomware behavior.

These rules are managed automatically to maintain a focused data-security experience. You can view analytics rules in **Threat Management → Detection Rules → Analytics Rules**. Detections are automatically tagged with 'DDR' to help you prioritize data-specific risks.

> **Note:** **Notes:**
>
> **Note:** * For more information about detection rules, see the Cortex Cloud Detection Rules documentation.
> * For more information about analytics, see the Cortex Cloud Analytics documentation.
> **Note:** * For a detailed description of each analytics alert, the behavior it identifies, and its required data sources, see the Cortex Analytics Alert Reference.

## View DDR cases and issues

You can view and manage the resulting DDR detections in either of the following ways:

* **Cortex DDR Dashboard:** The primary view for DDR threats. The [Cortex DDR Dashboard](../inventory-and-monitoring/dashboards-and-reports/data-security-dashboards/cortex-ddr-dashboard.md) shows your open DDR issues in real time, including open issues by severity and age, mean time to remediate (MTTR), the issue burndown, and MITRE ATT\&CK coverage. Select an issue to open it in the investigation view.
* **Cases and Issues views:** Go to the **Cases and Issues** views to view and manage the detections directly. DDR detections are tagged with 'DDR', so you can use the tag to find them.

## Data sources for threat detection

DDR threat detection relies on continuous log ingestion from your cloud and SaaS environments. Once onboarded, these logs provide the raw data required by the Cortex Analytics engine to baseline normal user behavior and identify anomalies across your entire data estate, such as unauthorized data access or mass file downloads.

For detailed instructions on how to ingest logs from each data source, see the documentation on data sources and connectors
