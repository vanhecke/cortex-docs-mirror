---
description: >-
  Learn how to monitor Cortex XSIAM data ingestion, set quota alerts, and manage
  storage, retention, and compute costs.
---

# License usage and guardrails

### Monitor usage

The **Data Ingestion** dashboard shows:

* **Analytics Daily Consumption** and **Daily Quota Consumption**: Analytics-tier ingestion against your licensed daily amount.
* **Top Data Sources**: the largest contributors, to target filtering or tier changes.

Only Analytics-tier ingestion counts toward the daily quota. Cortex Data Lake-tier ingestion, Cortex XDR agent data, and some Palo Alto Networks logs are counted separately or are non-billable. See [Data Ingestion](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards/data-ingestion).

### Set usage alerts

Create a correlation rule or scheduled report on ingestion metrics to notify administrators when consumption approaches a threshold, for example 90% of the daily quota. See [Monitor data ingestion health, missing logs, and latency](broken-reference).

### Keep costs predictable

* Route high-volume, low-value data to the [Cortex Data Lake tier](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/configure-cortex-data-lake-tier).
* Drop unneeded events or fields with parsing rules.
* Apply extended retention only to the datasets that need it.
* Monitor compute-unit usage for cold-storage queries. See [Manage compute units](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/manage-compute-units).

For license tiers, add-ons, and capacity, see [Cortex XSIAM license tiers and product licenses](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/learn-about-cortex-xsiam/cortex-xsiam-product-licenses). Usage is also subject to the [Fair Usage policy for Cortex XSIAM](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/reference/fair-usage-policy-for-cortex-xsiam).
