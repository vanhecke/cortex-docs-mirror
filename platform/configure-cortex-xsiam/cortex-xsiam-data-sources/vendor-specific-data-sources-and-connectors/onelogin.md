# OneLogin
> Configure the OneLogin data source and connector for Cortex XSIAM.
Applies to: XSIAM
Other versions: DSPM `../../../cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/onelogin.md`; XDR `../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/onelogin.md`; XSIAM `onelogin/onelogin.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/onelogin

You can configure collecting OneLogin logs and data using a Standard Collector, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Standard Collector overview | Forward logs and data to Cortex XSIAM from OneLogin via the OneLogin REST APIs using the OneLogin data source. |
| Link to Standard Collector instructions | The following types of data can be ingested from OneLogin:

- Log collection

- Events: User logins, administrative operations, provisioning, and a list of all OneLogin event types

- Directory

- Users: Lists of users.

- Groups: Lists of groups.

- Apps: Lists of apps.

For more information, see [Ingest logs and data from OneLogin](onelogin/ingest-logs-and-data-from-onelogin.md).
|
| Link to content pack/integration details (onboarded prior to July 26, 2026) | The [OneLogin](https://cortex.marketplace.pan.dev/marketplace/details/OneLogin) content pack provides capabilities for simple customer authentication and streamlined workforce identity operations utilizing APIs. It includes one modeling rule for data normalization and the following integration:

- [OneLogin Event Collector](https://xsoar.pan.dev/docs/reference/integrations/one-login-event-collector): Use this integration to gather simple customer authentication and streamlined workforce identity operations with the **`onelogin-get-events`** command.

|
| Link to connector (onboarded after July 26, 2026) | [OneLogin](onelogin/onelogin.md) |
