# Salesforce
> Configure the Salesforce data source and connector for Cortex.
Applies to: XSIAM XDR CLOUD-RT
Other versions: CLOUD-PM AGENTIX `../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/salesforce.md`; DSPM `../../../cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/salesforce.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/salesforce, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/salesforce, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/salesforce

[only XDR]

Here are the articles in this section:

* [ingest-logs-and-data-from-salesforce](salesforce/ingest-logs-and-data-from-salesforce.md)
* [ingest-and-run-salesforce-automation-and-remediation](../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/salesforce/ingest-and-run-salesforce-automation-and-remediation.md)

[/only]

You can configure collecting Salesforce logs and data using a standard collector, content pack integration (onboarded prior to July 26, 2026), or connector:

[only XSIAM CLOUD-RT]

| Collection Method | Description |
|---|---|
| Standard collector overview | Ingests Audit Trail and Security Monitoring event logs, including:

[/only]

[only XDR]

| Salesforce instance configuration method | Description |
|---|---|
| Standard Collector | Ingests Audit Trail and Security Monitoring event logs, including:

[/only]

- Login history

- Setup audit trail

- Flow Execution events

- Transaction Security events

- Content Distribution events

- Package Install events

[only XSIAM CLOUD-RT]

|
| Link to standard collector | [Ingest logs and data from Salesforce](salesforce/ingest-logs-and-data-from-salesforce.md) |
| Link to content pack/integration details (onboarded prior to July 26, 2026) | Includes the:

- [SalesforceV2](https://cortex.marketplace.pan.dev/marketplace/details/SalesforceV2/) content pack, which provides CRM services and automations and contains the Salesforce v2 (Community Contribution) integration.

- [Salesforce Fusion](https://cortex.marketplace.pan.dev/marketplace/details/SalesforceFusion/) content pack, which executes CRUD operations for employee lifecycle processes and contains the Salesforce Fusion IAM integration.

[/only]

[only XSIAM]

|
| Link to connector | [Salesforce connector](salesforce/ingest-and-run-salesforce-automation-and-remediation.md): Uses the [Salesforce](https://cortex.marketplace.pan.dev/marketplace/details/Salesforce/) content pack to provide full CRM services for data security, automation and remediation, security posture, and identity posture. Includes the following integrations:

[/only]

[only XDR]

|
| Link to standard collector | [Ingest logs and data from Salesforce](salesforce/ingest-logs-and-data-from-salesforce.md) |
| Link to connector | [Salesforce connector](../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/salesforce/ingest-and-run-salesforce-automation-and-remediation.md): Uses the [Salesforce](https://cortex.marketplace.pan.dev/marketplace/details/Salesforce/) content pack to provide full CRM services for data security, automation and remediation, security posture, and identity posture. Includes the following integrations:

[/only]

[only CLOUD-RT]

|
| Link to connector | Salesforce connector: Uses the [Salesforce](https://cortex.marketplace.pan.dev/marketplace/details/Salesforce/) content pack to provide full CRM services for data security, automation and remediation, security posture, and identity posture. Includes the following integrations:

[/only]

- Salesforce IAM: Performs Identity Lifecycle Management operations.

- Salesforce: Provides CRM services.

|
