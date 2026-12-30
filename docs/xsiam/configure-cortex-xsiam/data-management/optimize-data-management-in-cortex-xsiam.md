# Optimize data management in Cortex XSIAM

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Optimize data management in Cortex XSIAM
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/optimize-data-management-in-cortex-xsiam
Products: cortex-xsiam, data-retention
Summary: Learn more about the differences between the Cortex XSIAM data management solutions.
> **Note:** #### Licenses
>
> **Note:** * The Cortex Data Lake tier is only available with an active Cortex XSIAM NG SIEM, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license.
> * The Data Pipeline is available as an optional add-on to optimize data collection and achieve GB savings.
> **Note:** * Federated Search is not enabled by default. To enable it in your tenant, contact your [Customer Support Team](https://support.paloaltonetworks.com/Support/Index).

In modern security operations, balancing the need for comprehensive visibility with the reality of high data volumes and ingestion costs is a constant challenge. Cortex XSIAM addresses this by offering flexible data management solutions designed to align with the specific security value, ingestion requirements, and compliance needs of different log types.

By categorizing data into Analytics or Data Lake tiers, utilizing the Data Pipeline, organizations can selectively send high-value logs for real-time AI/ML processing and detection, while other logs are stored in a cost-effective tier. Furthermore, Cortex XSIAM provides Federated Search, a query mechanism designed to provide unified access to distributed data sources/connectors without requiring pre-ingestion or centralization. This capability enables you to query data in place, reducing the operational costs associated with the ingestion process and long-term data retention.

**Comparison of data management solutions**

The following table breaks down the differences between the internal ingestion tiers, the Data Pipeline capabilities, and the Federated Search solution to help you determine the best approach for your data.

- **Primary Goal**: Detection and Response — Compliance, Investigation, and Threat Hunting — Filtering and sampling data before ingestion to optimize costs. — Compliance and Historical Search
- **Best For**: High-value security logs needed for real-time AI/ML detection. — High data volume, but low value in terms of real-time security, needed for compliance or as investigation supporting data — Ingestion Cost Management — Massive historical archives or data you want to manage in your own cloud storage (AWS/GCP/Azure)
- **Data Location**: Ingested and stored in Cortex XSIAM — Ingested and stored in Cortex XSIAM — Analytics or Data Lake storage. — Not Ingested. Stays in your Azure Blob/S3/GCS buckets.
- **AI/ML Analytics**: Full AI/ML analytics support — None — Only when ingested by Analytics tier — None
- **Correlation Rules**: Full support — Full Support (consumes Compute Units) — None at the data filtering stage (supported once ingested by Analytics or Data Lake) — None (Search only)
- **Usage Model**: Usage included (subject to limits) — Consumes Compute Units — Usage included (subject to limits) — Consumes Compute Units
- **Key Restriction**: Cannot store PANW Firewall logs in Data Lake Tier
- **Key Restriction**: No Cortex Data Model (XDM) data modeling
- **Key Restriction**: No OOTB Analytics
- **Decision Criteria**: Real time AI/ML detection
- **Decision Criteria**: Heavy query and access usage
- **Examples**: Any of the primary data sources like Firewall, Identity, Endpoint, Cloud audit log, and network logs (such as, Cloud Flow, WAF, Load Balancer, and NetFlow) for critical or sensitive environments. — Non-critical Application logs and high-volume Network logs (Cloud Flow, WAF, Load Balancer, raw NetFlow) from non-critical environments.
> **Note:**
> If a data source is heavily used for real-time Detection and Response (whether out-of-the-box Cortex XSIAM detections or user-defined rules), we recommend ingesting it via the Analytics tier, which includes all real-time detection capabilities.
 | Filtering heartbeat logs or sampling CDN logs while sending security events to the Analytics tier.                                                                     | Given they follow the supported formats (CSV, Parquet, JSONL) and Hive structure:
1. Raw application logs
2. CDN Logs, such as Akamai and Cloudflare: High-volume edge traffic logs stored in S3/Blob storage.
3. Database Audit Logs, such as RDS and SQL Audit: Compliance-heavy logs that prove "who accessed what table" years ago.
4. Any structured data you export from other systems, such as HR data dumps and old SIEM archives, into a "Hive" folder structure, such as `ds=2024-01-01/`, in your cloud bucket. Cortex XSIAM can query these directly.
 |
