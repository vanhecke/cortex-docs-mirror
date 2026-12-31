# Data retention
> Learn about Cortex XSIAM data retention periods, storage tiers, lifecycle options, and ways to manage retention costs.
Applies to: XSIAM
Other versions: CLOUD-PM CLOUD-RT `../../get-started/understand-license-plans/data-retention.md`; CLOUD-PM CLOUD-RT `../../insights-and-tips-cortex-cloud/data-and-platform-administration/data-retention.md`; XDR `../../insights-and-tips-cortex-xdr/data-and-platform-administration/data-retention.md`; XSIAM `../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-retention.md`
src: cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/data-retention

### Default retention

| Data type | Default retention |
|---|---|
| Ingested data (hot storage) | 31 days |
| Cases and issues | 186 days |
| Agentic AI chats and artifacts | 186 days |
| Forensic data (Forensics add-on) | 365 days |
| Management audit logs | 365 days |
| Query data | 186 days |

### Storage tiers

| Tier | Use it for | Searchable |
|---|---|---|
| **Hot storage** (Analytics tier) | Active detection, investigation, and hunting | Yes, fully, with analytics |
| **Cold storage** | Long-term retention for compliance and historical investigations | Yes, with XQL queries that consume compute units |
| **Cortex Data Lake tier** | High-volume data that doesn't need real-time analytics | Yes, with XQL. Correlation rules are supported. |

Data automatically moves through the lifecycle you purchase. Data is written to cold storage on ingestion and becomes accessible there when its hot retention period ends. Cold storage requires a minimum of six months and must be in place from the start; data that was never sent to cold storage cannot be added later.

### Extend retention

* **Period-Based Retention – Hot Storage:** Extend hot retention for all datasets in monthly increments.
* **Additional Hot Storage:** Extend retention for selected datasets (minimum 1,000 GB). Set the retention plan for each dataset in **Dataset Management**.
* **Period-Based Retention – Cold Storage:** Lower-cost, long-term retention (minimum six months).
* **Additional Cases and Issues retention.**

### Optimize cost for high-volume data

* Route high-volume, low-value data to the [Cortex Data Lake tier](../../configure-cortex-xsiam/data-management/configure-cortex-data-lake-tier.md).
* Filter or drop unneeded fields and events with parsing rules before ingestion.
* Apply longer retention only to the datasets that need it.

See [Data retention](../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-retention.md), [Data storage lifecycle](../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-storage-lifecycle.md), and [Dataset management](../../configure-cortex-xsiam/data-management/dataset-management.md).

**Note:**
Make retention changes while your current license is active. Data that has passed its retention period is purged and can't be recovered.
