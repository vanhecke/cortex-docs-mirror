# Ingest data from Prisma Access
> Ingest Prisma Access data into Cortex.
Applies to: XSIAM XDR
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/prisma-access/ingest-data-from-prisma-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/prisma-access/ingest-data-from-prisma-access

You can forward data from Prisma Access to Cortex. When your Cortex tenant begins receiving detection data, it begins stitching logs with other Palo Alto Networks-generated logs to form stories. Use the XQL Search to query the data.

Collection of data from multiple accounts is supported. Super User permissions on both the Cortex tenant accounts and the Prisma Access accounts are required for this use case.

New tenants (and tenants upgraded from Cortex to Cortex) will work with the new direct integration of Next-Generation Firewall and Panorama into Cortex. For such tenants, there’s no option to use the Strata Logging Service integration.

For tenants where customers have integrated directly with Strata Logging Service, the configured integrations, such as Next-Generation Firewall and Prisma Access, can be migrated to Cortex in either of the following ways before the license expires:

* More than two weeks before the license for existing integrations with Strata Logging Service expires, manually migrate the integrations, using the corresponding **Migrate Devices** buttons on the **Data Sources & Integrations** page. Make sure you select all your devices to connect directly to Cortex.
*   Two weeks prior to the end of your Strata Logging Service license, Cortex will automatically migrate your integrations to your Strata Logging Service.

### Note
Roll-back of Strata Logging Service integration migration is not supported.

**Warning:**
### Prerequisite

Configuration of data ingestion from multiple accounts requires Super User permissions in both Cortex tenant and Prisma Access accounts.

**Note:**
If you change a device region, you must first disconnect the device from Cortex and then reconnect it after the region change is complete.

The logs ingested by Prisma Access are the same as the logs ingested by Next-Generation Firewall. For more information, refer to [Ingest data from Next-Generation Firewall](../next-generation-firewall/ingest-data-from-next-generation-firewall.md).

To ingest detection data from Prisma Access:

1. Navigate to **Settings** → **Data Sources & Integrations**.
2.  On the **Data Sources & Integrations** page, click **+ Add New**, search for **Prisma Access**, then hover over it and click **Add** or **Add Instance**.

[only XSIAM]

### Note
Cortex XSIAM does not validate your Prisma Access account credentials. You must ensure the account has been deployed for data to stream.

[/only]

[only XDR]

### Note
Cortex XDR does not validate your Prisma Access account credentials. You must ensure the account has been deployed in order for data to stream.

[/only]

3. In the **Connect Prisma Access** dialog box, you can choose to connect Prisma Access to this account or other accounts.
   * To connect Prisma Access to this account, continue to the next step.
   * To connect Prisma Access to other accounts, click **Connect Prisma Access from other accounts** and select the account from the accounts listed.
4. **Select log types**: You can either select the specific logs to ingest from this instance, or choose **Select all** to ingest all of them.
5.  Click **Connect**.\
    Connection can take up to several minutes.

    On the **Data Sources & Integrations** page, expand Prisma Access to track the status of your instance.
6.  Validate that your data is streaming.

    To ensure the data is streaming into your tenant, using XQL, query Next-Generation Firewall raw datasets `panw_ngfw_<*>_raw` using the field: `is_prisma_mobile`.
7.  (Optional) Manage your Instance.

    After you create the Prisma Access instance, on the **Data Sources & Integrations** page, expand the Prisma Access integration to track the connection, or, if you want, to **Delete** the instance.
