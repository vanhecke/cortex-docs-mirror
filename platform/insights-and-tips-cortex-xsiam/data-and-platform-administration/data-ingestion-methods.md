# Data ingestion methods
> Learn how Cortex ingests endpoint, on-premises, cloud, identity, and third-party data using collectors, integrations, and Broker VMs.
Applies to: XSIAM XDR
src: cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/data-ingestion-methods, cortex-xdr/insights-and-tips-cortex-xdr/data-and-platform-administration/data-ingestion-methods

Cortex is a cloud-delivered (SaaS) platform. The management console, analytics, and storage run in Palo Alto Networks' cloud. You deploy lightweight components on-premises only to collect data and run actions inside your network.

### Ingestion methods

| Method | Use it for | Examples |
|---|---|---|
| **Cortex XDR agent** | Endpoint telemetry and protection | Windows, macOS, Linux, and mobile endpoints |
| **Broker VM** (on-premises virtual appliance) | Sources that can't send directly to the cloud | Syslog (CEF, LEEF, and raw), Windows Event Collector, database, CSV, FTP, Kafka, NetFlow |
| **XDR Collector** | Log collection from servers without the full agent | Windows event logs and Linux log files |
| **HTTP Log Collector** | Sources that push logs over HTTPS | Raw, JSON, CEF, or LEEF |
| **Native cloud and API collectors** | SaaS and cloud services | Microsoft 365, Okta, Microsoft Entra ID, Zscaler, Google Workspace, and more |
| **Cloud storage and streaming** | Bulk cloud logs | Amazon S3, Azure Event Hub, Google Cloud Pub/Sub |
| **Marketplace integrations** | Alerts, enrichment, and two-way actions | EDR, email security, vulnerability management, ITSM |

[only XSIAM]

See [Broker VM data collector applets](../../configure-cortex-xsiam/data-management/broker-vm/set-up-and-configure-broker-vm/broker-vm-data-collector-applets.md), [XDR Collectors](../../configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/xdr-collectors.md), [HTTP Log Collector](../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/http-log-collector.md), [Amazon S3](../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3.md), [Azure Event Hub](../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/azure-event-hub/ingest-logs-from-microsoft-azure-event-hub.md), and [Ingest logs and data from a GCP Pub/Sub](../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/google/google-cloud-platform/ingest-logs-and-data-from-a-gcp-pub-sub.md).

[/only]

[only XDR]

See Broker VM data collector applets, XDR Collectors, HTTP Log Collector, Amazon S3, Azure Event Hub, and Ingest logs and data from a GCP Pub/Sub.

[/only]

### On-premises components

| Component | Purpose | Required? |
|---|---|---|
| Cortex XDR agent | Endpoint protection and telemetry | For endpoint coverage |
| Broker VM | Local log collection and secure tunnel to the tenant | When you collect on-premises logs such as syslog |
| XDR Collector | Agent-based log forwarding from servers | Optional alternative to the Broker VM for host logs |
| Engine | Runs integrations and playbook actions inside your network, such as disabling a user in on-premises Active Directory | Only when automations need to reach internal resources |

### Cloud coverage

[only XSIAM]

Onboard AWS, Microsoft Azure, Google Cloud, Oracle Cloud Infrastructure, and Alibaba Cloud for audit logs, flow logs, and asset discovery. See [Cloud service provider (CSP) onboarding](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding.md).

[/only]

[only XDR]

Onboard AWS, Microsoft Azure, Google Cloud, Oracle Cloud Infrastructure, and Alibaba Cloud for audit logs, flow logs, and asset discovery. See Cloud service provider (CSP) onboarding.

[/only]

### Identity providers

[only XSIAM]

Ingest authentication and directory data from providers such as Microsoft Entra ID, Okta, Ping Identity, and on-premises Active Directory. Identity data powers identity analytics and user behavior detections. See [Okta](../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/okta.md) and [Ping Identity](../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/ping-identity/pingone/ping-identity.md).

[/only]

[only XDR]

Ingest authentication and directory data from providers such as Microsoft Entra ID, Okta, Ping Identity, and on-premises Active Directory. Identity data powers identity analytics and user behavior detections. See Okta and Ping Identity.

[/only]

### Third-party sources

For per-vendor ingestion steps, browse the vendor-specific data sources in the Cortex documentation. Many sources can be onboarded in minutes once you have API credentials. Sources that send syslog through a Broker VM need the applet configured first.
