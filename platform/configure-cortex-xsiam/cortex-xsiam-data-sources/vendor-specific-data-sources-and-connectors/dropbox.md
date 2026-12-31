# Dropbox
> Configure the Dropbox data source and connector for Cortex XSIAM.
Applies to: XSIAM
Other versions: DSPM `../../../cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/dropbox.md`; XDR CLOUD-RT `../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/dropbox.md`; XSIAM `dropbox/dropbox.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/dropbox

You can configure collecting Dropbox logs and data using a standard data source, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Standard data source overview | Forward different types of data from Dropbox Business accounts to Cortex XSIAM using the Dropbox data source. |
| Link to standard data source instructions | The following types of data can be ingested from Dropbox:

- Log collection

- Events

- Directory and metadata

- Member Devices

- Users

- Groups

For more information, see [Ingest logs and data from Dropbox](dropbox/ingest-logs-and-data-from-dropbox.md).
|
| Links to content pack/ integration details (onboarded prior to July 26, 2026) | The [Dropbox](https://cortex.marketplace.pan.dev/marketplace/details/Dropbox/) content pack fetches and collects security events from Dropbox logs. It includes Correlation Rules, Modeling Rules, Parsing Rules, a Playbook, and a Cortex XSIAM Dashboard. It also includes the following integration:

- [Dropbox Event Collector](https://xsoar.pan.dev/docs/reference/integrations/dropbox-events-collector): Use this integration to collect events from Dropbox logs. It contains commands such as **`dropbox-auth-start`** to initiate the authorization process, **`dropbox-auth-complete`** to finish authorization, **`dropbox-auth-test`** to check connectivity, **`dropbox-auth-reset`** to reset authentication, and **`dropbox-get-events`** to retrieve events.

|
| Link to connector (onboarded after July 26, 2026) | [Dropbox](dropbox/dropbox.md) |
