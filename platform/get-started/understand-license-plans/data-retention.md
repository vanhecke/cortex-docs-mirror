# Data retention
> Learn more about the default retention periods for all Cortex licenses and the available retention add-ons.
Applies to: CLOUD-PM CLOUD-RT
Other versions: CLOUD-PM CLOUD-RT `../../insights-and-tips-cortex-cloud/data-and-platform-administration/data-retention.md`; XDR `../../insights-and-tips-cortex-xdr/data-and-platform-administration/data-retention.md`; XSIAM `../../insights-and-tips-cortex-xsiam/data-and-platform-administration/data-retention.md`; XSIAM `../../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-retention.md`
src: cortex-cloud-posture-management/get-started/understand-license-plans/data-retention, cortex-cloud-runtime-security/get-started/understand-license-plans/data-retention

After purchasing your license retention add-ons, you can view details about your Cortex licenses and retention add-ons by selecting **Settings** → **Cortex License**. For more information on your storage license details, see [Dataset Management](../../configure-cortex-xsiam/data-management/dataset-management.md).

### **Default retention periods**

The following table summarizes the default retention periods for Cortex:

| Data Type | Default Retention Period |
|---|---|
| Ingested data | 31 days |
| Cases and Issues data | 186 days **Note** Case data is retained according to the **Last Updated** date. Issue data is retained according to the **Observation Time**. Data collected within these dates is kept and displayed for 186 days. To ensure the accuracy of issues, Cortex provides a grace period of up to 31 days for issues displayed in the Issues View, Issues table, and Cases View. |
| Agentic AI chats and artifacts | 186 days |
| Forensic data | 365 days **Note** Requires the Forensics add-on. |
| Audit logs | 365 days |
| Query data | 186 days |

### **Retention add-ons**

Retention add-ons are provided for ingested data and Cases and Issues data. Minimum requirements are dependent on the license type. You can purchase one or more of the following add-ons:

| Feature | Description |
|---|---|
| Additional Cases and Issues Retention | An additional 31-day hot storage of Case and Issue data apart from the default 186 days.
Available for purchase per month for each endpoint. This retention add-on also extends agentic AI chats and artifacts retention by 31 days.
|
| Period-Based Retention - Hot Storage (All datasets) | Fully searchable storage for investigation and threat hunting of ingested data, and Cases and Issues data.
Requires purchasing a minimum of one month of the additional retention.
|
| Additional Hot Storage (Selected datasets) | Flexible hot storage-based retention to help accommodate varying storage requirements for different retention periods and datasets. Fully searchable storage for investigation and threat hunting of ingested data.
Available for purchase with storage for a minimum of 1,000 GB.
|
| Period-Based Retention - Cold Storage | Lower-cost storage of ingested data for long-term compliance needs with limited search options.
Requires purchasing a minimum of six months of additional retention.
|
