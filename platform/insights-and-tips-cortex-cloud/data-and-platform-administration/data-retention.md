# Data retention
> Learn about data retention periods, storage tiers, lifecycle options, and ways to manage retention costs in Cortex.
Applies to: CLOUD-PM CLOUD-RT
Other versions: CLOUD-PM CLOUD-RT `../../get-started/understand-license-plans/data-retention.md`; XDR `../../insights-and-tips-cortex-xdr/data-and-platform-administration/data-retention.md`; XSIAM `../../insights-and-tips-cortex-xsiam/data-and-platform-administration/data-retention.md`; XSIAM `../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-retention.md`
src: cortex-cloud-posture-management/insights-and-tips-cortex-cloud/data-and-platform-administration/data-retention, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/data-and-platform-administration/data-retention

### Default retention

| Data type | Default retention |
|---|---|
| Ingested data | 31 days |
| Cases and issues | 186 days |
| Agentic AI chats and artifacts | 186 days |
| Forensic data (Forensics add-on) | 365 days |
| Audit logs | 365 days |
| Query data | 186 days |

### Retention add-ons

* **Additional Cases and Issues Retention:** 31 days of hot storage per month, per endpoint.
* **Period-Based Retention – Hot Storage** (all datasets, minimum one month).
* **Additional Hot Storage** (selected datasets, minimum 1,000 GB).
* **Period-Based Retention – Cold Storage** (minimum six months).

Minimum requirements depend on your license type. View purchased retention in **Settings** → **Cortex License**. See [Data retention](../../get-started/understand-license-plans/data-retention.md).
