# Data retention
> Learn about data retention periods, storage tiers, lifecycle options, and ways to manage retention costs in Cortex XDR.
Applies to: XDR
Other versions: CLOUD-PM CLOUD-RT `../../get-started/understand-license-plans/data-retention.md`; CLOUD-PM CLOUD-RT `../../insights-and-tips-cortex-cloud/data-and-platform-administration/data-retention.md`; XSIAM `../../insights-and-tips-cortex-xsiam/data-and-platform-administration/data-retention.md`; XSIAM `../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-retention.md`
src: cortex-xdr/insights-and-tips-cortex-xdr/data-and-platform-administration/data-retention

Default retention depends on your Cortex XDR license.

| Data type | Per Endpoint / Cloud per Host | Per GB | Prevent |
|---|---|---|---|
| Ingested data | 31 days | 31 days | Not included |
| Cases and issues | 186 days | 186 days | 186 days |
| Agentic AI chats and artifacts | 186 days | 186 days | Not listed |
| Query data | 186 days | 186 days | 186 days |
| Forensic data (Forensics add-on) | 365 days | Not listed | Not included |

### Retention add-ons

* **Additional 31-day hot storage for cases and issues** (per endpoint or per GB). This also extends agentic AI chats and artifacts.
* **Period-based hot storage:** Fully searchable retention for ingested data, cases, and issues (minimum one month).
* **Period-based cold storage:** Lower-cost retention for ingested data, with limited search (minimum six months).

View your purchased add-ons in **Settings** → **Cortex XDR License**. See Data retention in Cortex XDR, Data storage lifecycle, and Dataset management.
