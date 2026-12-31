# How to configure the scanning settings for supported services
> Configure scanning settings for supported services in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: automations-and-soar
Other versions: DSPM `../../../../cortex-data-security-data-sources-and-connectors/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services.md`; DSPM `../../../../onboard-and-configure/post-onboarding/how-to-configure-the-scanning-settings-for-supported-services.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/manage-instances/how-to-configure-the-scanning-settings-for-supported-services

**Note:**
### Notice

This feature is included with a Cortex Premium license. It is also included with any other Cortex license that has the Cloud Posture Security or Cloud Runtime Security add-on.

1. In the lower left area, click **Settings** → **Data Sources & Integrations**.
2. On the **Data Sources & Integrations** page, click a cloud service provider or other data source and then click the **View Details** link.
3. On the **Cloud Instances** screen, click an instance name link. A screen displaying the instance name opens.
4. At the bottom of the screen, under **Accounts** (AWS), **Subscriptions** (Azure), or **Projects** (GCP), right-click an item in the list and then in the context menu, select **Edit**.
5. In the screen that opens, under **Data assets classification options**, you can do the following:
   * Select or deselect managed services, which are native cloud services that are managed directly by your cloud provider, such as AWS, Azure, or GCP.
   * Select or deselect self-managed assets, which are databases that you run on your cloud virtual machines.
   *   Configure a cadence indicating how often a scan should be performed.

### Note
If you do not select a scanning cadence, the default setting is applied. For more information, contact your [Customer Support team](https://support.paloaltonetworks.com/Support/Index).

6.  Click **Save**.

[only XSIAM CLOUD-RT]

    For more information about supported assets in Cortex Data Security, see [Supported assets in Cortex](../../../../data-security/supported-assets-in-cortex-data-security.md).

[/only]

[only XDR CLOUD-PM]

    For more information about supported assets in Cortex Data Security, see Supported assets in Cortex Data Security.

[/only]
