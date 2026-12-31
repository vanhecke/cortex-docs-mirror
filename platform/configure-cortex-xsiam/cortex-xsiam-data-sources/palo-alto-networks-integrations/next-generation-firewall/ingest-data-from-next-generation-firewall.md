# Ingest data from Next-Generation Firewall
> Configure Next-Generation Firewall and Panorama devices for Cortex.
Applies to: XSIAM XDR
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/next-generation-firewall/ingest-data-from-next-generation-firewall, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/next-generation-firewall/ingest-data-from-next-generation-firewall

[only XDR]

**Note:**
**License**

Requires the Data Collection add-on.

[/only]

You can forward firewall data from your Next-Generation Firewall (NGFW) and Panorama devices to Cortex.

Collection of firewall data from multiple accounts is supported. Super User permissions on both the Cortex tenant accounts and the NGFW or Panorama accounts are required for this use case.

When you onboard through Panorama, the firewalls are sending the logs directly. As a result, you may need to enable duplicate logging on the firewalls to send to both cloud logging and Panorama.

New tenants (and tenants upgraded from Cortex to Cortex) will work with the new direct integration of Next-Generation Firewall and Panorama into Cortex. For such tenants, there’s no option to use the Strata Logging Service integration.

For tenants where customers have integrated directly with Strata Logging Service, the configured integrations, such as Next-Generation Firewall and Prisma Access, can be migrated to Cortex in either of the following ways before the license expires:

* More than two weeks before the license for existing integrations with Strata Logging Service expires, manually migrate the integrations, using the corresponding **Migrate Devices** buttons on the **Data Sources & Integrations** page. Make sure you select all your devices to connect directly to Cortex.
*   Two weeks prior to the end of your Strata Logging Service license, Cortex will automatically migrate your integrations to your Strata Logging Service.

### Note
Roll-back of Strata Logging Service integration migration is not supported.

**Warning:**
### Prerequisite

Ensure that you have completed the following on the NGFW or Panorama side:

* For Panorama only, ensure that the Panorama Cloud Services plugin is installed.
* Enable log forwarding profiles on firewall rules.

On the Cortex side, ensure that you have user role permissions for **Data Collection > Data Sources & Integrations**.

Configuration of data ingestion from multiple accounts requires Super User permissions on both the Cortex tenant and on the device accounts.

**Note**: Cross Customer Support Portal (CSP) is supported only within the same SFDC hierarchy. Consequently, MSSP use cases where the customer owns one end of the solution are not supported.

**Note:**
* If you change a device region, you must first disconnect the device from Cortex and then reconnect it after the region change is complete.
* If your firewalls are located in a different region, or bandwidth issues are encountered due to large log size, you can ingest NGFW logs in CEF format, using the Syslog collector. However, the Syslog solution is not as powerful nor as comprehensive as this data collector, and should only be used when this data collector cannot be used. For more information, see [Ingest Next-Generation Firewall logs using the Syslog collector](ingest-next-generation-firewall-logs-using-the-syslog-collector.md).

### Set up detection data ingestion

**Note:**
In the following procedure, general information is provided for NGFW and Panorama. For detailed instructions, consult the documentation for your specific devices and Panorama version.

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. On the **Data Sources & Integrations** page, click **+ Add New**, search for **NGFW**, then hover over and click **Add**.
3.  Select **Add NGFW Device** or **Add Panorama Device**, and then do one of the following:

    * For devices in your account, select one or more devices from **Select FW/Panorama devices**.
    *   To include devices from other accounts, select **Select devices from other accounts**, and then select one or more FW or Panorama devices from other accounts. For cross-account connections, you must have Super User permissions on the Cortex tenant account and the device account.

### Important
This cross-account support is limited to the same SFDC hierarchy; it does not extend to MSSP scenarios where the customer and provider own separate ends of the solution.

[only XSIAM]

    Devices already connected are listed at the end. A device may be connected via Strata Logging Service or via Cortex XSIAM. Rectify any streaming issues that may arise by checking configurations for the relevant connection type (Strata Logging Service or Cortex XSIAM).
4. **Select log types**: You can either select the specific logs to ingest from this instance, or choose **Select all** to ingest all of them.
5. To complete the onboarding process of your devices, on the **Next Steps to Connect Your Devices** page, expand the relevant device version, and follow the corresponding instructions.
6.  Click **Connect** to establish the instance.

    Connection is established regardless of the firewall credential status and can take up to several minutes, select **Sync now** to refresh your instances.
7. Ensure that you pull your cloud logging licenses on the firewall before proceeding to configure the firewall.
8.  In the user interface for setting up firewalls, for Strata Logging Service/Cloud Logging, enable the following options directly or using device templates.

[/only]

[only XDR]

    Devices already connected are listed at the end. A device may be connected via Strata Logging Service, or via Cortex XDR. Rectify any streaming issues that may arise by checking configurations for the relevant connection type (Strata Logging Service or Cortex XDR).
4. **Select log types**: You can either select the specific logs to ingest from this instance, or choose **Select all** to ingest all of them.
5. To complete the onboarding process of your devices, on the **Next Steps to Connect Your Devices** page, expand the relevant device version, and follow the corresponding instructions.
6.  Click **Connect** to establish the instance.

    Connection is established regardless of the firewall credential status and can take up to several minutes, select **Sync now** to refresh your instances.
7. Ensure that you pull your cloud logging licenses on the firewall before proceeding to configure the firewall.
8.  In the user interface for setting up firewalls, for Strata Logging Service/Cloud Logging, enable the following options directly, or using device templates.

[/only]

    (For example, go to **Device** → **Setup** → **Management** → **Cloud Logging** section)

    1. Select **Enable Strata Logging Service**.
    2. Select **Enable Enhanced Application Logging**.
    3. (Optional, depending on your organization's requirements) Select **Enable Duplicate Logging (Cloud and On-Premise)**.
9.  Depending on your PAN-OS or Panorama version, generate either a certificate or PSK.

    For PAN-OS and Panorama versions 10.1 and later, each firewall requires a separate certificate. Certificates need to be requested through the Customer Support portal. To sign in to the portal, click [here](https://support.paloaltonetworks.com/Support/Index). For PAN-OS and Panorama versions 10.0 and earlier, you are only required to generate one global PSK for all the firewall devices.

[only XSIAM]

### Note
Cortex XSIAM does not validate your firewall credentials; you must ensure the certificates or PSK details have been updated in your firewalls for data to stream.

[/only]

[only XDR]

### Note
Cortex XDR does not validate your firewall credentials, you must ensure the certificates or PSK details have been updated in your firewalls in order for data to stream.

[/only]

10. Onboard the certificates.
11. Define a Log Forwarding profile.
12. Map the Log Forwarding profile to a Security Policy Rule.
13. Verify that the connection between the firewalls and Strata Logging Service is valid.
14. Push the configuration changes to the firewalls.
15. Validate that your data is streaming. It might be necessary to create traffic before you verify data streaming.

    To ensure the data is streaming into your tenant:

    * In your NGFW Standalone Firewall Devices, track the **Last communication** timestamp.
    * Run XQL Query: **dataset = panw\_ngfw\_system\_raw| filter log\_source\_id = "\[NGFW device SN]"**
16. (Optional) Manage your Instance.

    After you create the NGFW instance, on the **Data Sources & Integrations** page, expand the NGFW to track the status of your **Standalone Firewall Devices** and **Panorama Devices**.

    Select the ellipses to **Request Certificate**, if required, or **Delete** the instance.

**Note:**
* Delete removes a firewall that you added with **Add NGFW Device** (listed under **Standalone Firewall Devices**). Firewalls that you added through a Panorama device can't be deleted one at a time; you would have to remove the firewall from Panorama. If you may need to offboard firewalls one by one, add them with **Add NGFW Device** instead of through the Panorama device. To change an existing setup, first add the firewalls you want to keep with **Add NGFW Device**, and only then delete the Panorama device. If you delete the Panorama device first, its firewalls can stop sending logs to Cortex until they are added again.
* It can take an hour or longer after connecting the firewall in Cortex until you start seeing notifications that the certificate has been approved, and that the logging service license has appeared on the firewall.

[only XSIAM]

When Cortex XSIAM begins receiving detection data, the console begins stitching logs with other Palo Alto Networks-generated logs to form stories. Use the XQL Search dataset `panw_ngfw_*_raw` to query your data, where the following logs are supported:

[/only]

[only XDR]

When Cortex XDR begins receiving detection data, the console begins stitching logs with other Palo Alto Network-generated logs to form stories. Use the XQL Search dataset `panw_ngfw_*_raw` to query your data, where the following logs are supported:

[/only]

* Authentication Logs: panw\_ngfw\_auth\_raw
* File Data Logs: panw\_ngfw\_filedata\_raw
* Global Protect Logs: panw\_ngfw\_globalprotect\_raw
* Hipmatch Logs: panw\_ngfw\_hipmatch\_raw\*
* System Logs: panw\_ngfw\_system\_raw
* Threat Logs: panw\_ngfw\_threat\_raw\*
* Traffic Logs: panw\_ngfw\_traffic\_raw\*
* URL Logs: panw\_ngfw\_url\_raw\*
* User ID Logs: panw\_ngfw\_userid\_raw
* Configuration Logs: panw\_ngfw\_config\_raw
* Tunnel Logs: panw\_ngfw\_tunnel\_raw

\*These datasets use the query field names as described in the [Cortex schema](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference.html) documentation. For more information about the logs, see [Strata Logging Service Log Reference](https://docs.paloaltonetworks.com/strata-logging-service/log-reference).

**Note:**
**Note**

When using a multi-tenant firewall with virtual system (vsys) instances, the `_reporting_device_name` field presents the NGFW instance name, vsys\_name, and vsys\_id using the following format; `log_source_name>-<vsys_name>-<vsys_id>`.

For stitched raw data, you can query the `xdr_data` dataset or use any preset designated for stitched data, such as `network_story`. For query examples, refer to the in-app XQL Library. When relevant, Cortex can also generate Cortex issues (Analytics, Correlation Rules, IOC, and BIOC only) from Strata Logging Service detection data. While Correlation Rules issues are generated on non-normalized and normalized logs, Analytics, IOC, and BIOC issues are only generated on normalized logs.

**Note:**
IOC and BIOC issues are applicable to stitched data only, and are not available on raw data.

**Note:**
### Tip

You can see an overview of ingestion status for all log types, and a breakdown of each log type and its daily consumption quota on the NGFW Ingestion Dashboard.
