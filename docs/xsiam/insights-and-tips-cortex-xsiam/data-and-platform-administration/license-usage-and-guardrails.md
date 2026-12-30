# License usage and guardrails

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Data and platform administration > License usage and guardrails
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/license-usage-and-guardrails
Products: cortex-xsiam
Summary: Learn how to monitor Cortex XSIAM data ingestion, set quota alerts, and manage storage, retention, and compute costs.
### Monitor usage

The **Data Ingestion** dashboard shows:

* **Analytics Daily Consumption** and **Daily Quota Consumption**: Analytics-tier ingestion against your licensed daily amount.
* **Top Data Sources**: The largest contributors to target filtering or tier changes.

Only Analytics-tier ingestion counts toward the daily quota. Cortex Data Lake-tier ingestion, Cortex XDR agent data, and some Palo Alto Networks logs are counted separately or are non-billable. See [Data Ingestion](../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards/data-ingestion.md).

> **Note:** AI Prompt tasks pass only the context keys the prompt needs.

### Set usage alerts

Create a correlation rule or scheduled report on ingestion metrics to notify administrators when consumption approaches a threshold, for example, 90% of the daily quota. See [Monitor data ingestion health, missing logs, and latency](data-ingestion-health.md).

> **Note:** If using Autonomous playbooks, they are limited to 100 runs per hour.

### Keep costs predictable

* Route high-volume, low-value data to the [Cortex Data Lake tier](../../configure-cortex-xsiam/data-management/configure-cortex-data-lake-tier.md).
* Drop unneeded events or fields with parsing rules.
* Apply extended retention only to the datasets that need it.
* Monitor compute-unit usage for cold-storage queries. See [Manage compute units](../../configure-cortex-xsiam/data-management/manage-compute-units.md).

> **Note:** AI agents that run XQL queries don't consume compute units.

For license tiers, add-ons, and capacity, see [Cortex XSIAM license tiers and product licenses](../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses.md). Usage is also subject to the [Fair Usage policy for Cortex XSIAM](../../reference-and-developer-docs/reference/fair-usage-policy-for-cortex-xsiam.md).
