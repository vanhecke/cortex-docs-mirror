# Federated Search
> Use Federated Search to query supported external data sources in Cortex XSIAM.
Applies to: XSIAM
Other versions: XSIAM `../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/federated-search.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/federated-search

Federated Search is a query mechanism designed to provide unified access to distributed data sources without requiring pre-ingestion or centralization. This capability enables you to query data in place, significantly reducing the complexity and operational costs associated with the ingestion process and long-term data retention.

**Note:**
Federated Search is not enabled by default. To enable it in your tenant, contact your Customer Support Team.

Modern enterprises store massive volumes of data across multiple cloud providers and hybrid environments. Centralized data ingestion and warehousing may be insufficient or expensive for cold or regulatory-mandated data. Federated Search allows you to:

* De-couple data management from data analytics for cost optimization.
* Maintain economic solutions for long-term data storage.
* Perform on-demand incident response or compliance audits against existing long-term storage solutions without the overhead of ingestion.

The main use cases for Federated Search include:

* Case investigation: Querying events that occurred a long time ago, where the data might not have been ingested into Cortex XSIAM.
* Compliance audits: Accessing historical data needed for audits without the need for extensive ingestion.
* Long-term data storage: Providing an integrated solution for retaining data for many years.
* Data linking: Joining external datasets with ingested datasets for comprehensive and unified data analysis.

You can keep non-critical, high-volume data types in their native storage locations while preserving the ability to query this data using Cortex Query Language (XQL). This ensures that visibility is gained into a broader spectrum of data while maintaining the core value proposition of deep analytics on ingested data.

**Note:**
Federated search queries consume compute units, which are calculated according to timeframe, complexity, and any cross-cloud egress costs that may apply.

### Supported configurations

Federated Search supports the following configurations.

| PROPERTY | CONFIGURATION |
|---|---|
| Storage solutions | Amazon Web Services (AWS) S3; Google Cloud Storage (GCS); Azure Blob Storage |
| Formats | CSV; Parquet; JSONL **NOTE:** For optimal results, we recommend the Parquet format. Federated Search supports certain use cases of gzip compressed files. For additional information, please contact your support agent. |
| Partitioning/File Structure | Your data must be partitioned and must follow the Hive partitioning format, which uses key-value pairs. Partitions must be named in the yyyy-mm-dd format (for example, ds=2023-07-07). |
| Supported Regions | **AWS and Azure Blob Storage:** Any region. For data residency considerations, see Limitations below.; **GCS:** Depends on where your Cortex XSIAM tenant is hosted. See Limitations below. When you add an external dataset, the wizard lists only the regions available for your tenant. For where Cortex XSIAM tenants are hosted, see [Cortex XSIAM supported regions and data residency](../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/cortex-xsiam-supported-regions.md). |

### Limitations

The following limitations apply to Federated Search:

| LIMITATION | DESCRIPTION |
|---|---|
| AWS and Azure regions | You can configure your external bucket in any region, regardless of whether your Cortex tenant is located on a specific region server or a multi-region server. **Data Residency**: Cortex does not enforce region matching between your bucket and your tenant. Data from your external datasets is pulled into your Cortex tenant’s region. If you configure a bucket in a region different from your tenant’s location, the data will be transferred outside the bucket’s region. You must ensure this cross-region data transfer complies with your organization’s data residency and compliance requirements. |
| GCS regions | If your tenant is on a specific region server (and not on a multi-region server), the bucket must be in the same region as your tenant. If your tenant is on a multi-region server, you can only configure regions that are in the multi-region of your tenant. The bucket must be in the same multi-region as your Cortex tenant. For example, if your Cortex XSIAM tenant is located in the US multi-region, you can configure an external dataset only from regions in the US multi-region. |
| Queries | The following functions are not available in Federated Search and remain exclusive to fully ingested data: Complex, cross-source analytical functions, for example correlations, widgets, dashboards, playbooks, and APIs.; search, target and view XQL stages. |
