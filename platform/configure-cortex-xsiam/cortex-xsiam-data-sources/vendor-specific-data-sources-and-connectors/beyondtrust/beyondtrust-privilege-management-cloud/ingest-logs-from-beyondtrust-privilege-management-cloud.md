# Ingest logs from BeyondTrust Privilege Management Cloud
> Collect BeyondTrust Privilege Management Cloud data with Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/beyondtrust/beyondtrust-privilege-management-cloud/ingest-logs-from-beyondtrust-privilege-management-cloud, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/beyondtrust-privilege-management-cloud/ingest-logs-from-beyondtrust-privilege-management-cloud, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/beyondtrust/beyondtrust-privilege-management-cloud/ingest-logs-from-beyondtrust-privilege-management-cloud

[only XDR]

**Note:**
**License**

Requires the Data Collection add-on.

**Note:**
**Note**

This data source is only available in your tenant if the tenant was activated before October 1, 2025 with an active Data Collection add-on.

[/only]

If you use BeyondTrust Privilege Management Cloud, you can take advantage of Cortex investigation and detection capabilities by forwarding your logs to Cortex. This enables Cortex to help you expand visibility into computer, activity, and authorization requests in the organization, correlate and detect access violations, and query BeyondTrust Endpoint Privilege Management logs using XQL Search.

When Cortex starts to receive logs, Cortex can analyze your logs in XQL Search and you can create new Correlation Rules.

To integrate your logs, you first need to configure SIEM settings and an AWS S3 Bucket according to the specific requirements provided by BeyondTrust. You can then configure data collection in Cortex by configuring an Amazon S3 data collector for a generic log type using the Beyondtrust Cloud ECS log format.

Before you begin configuring data collection verify that you are using BeyondTrust Privilege Management Cloud version 21.6.339 or later.

Configure BeyondTrust Privilege Management Cloud collection in Cortex.

1.  Configure SIEM settings and an AWS S3 Bucket according to the requirements provided in the [BeyondTrust documentation](https://docs.beyondtrust.com/epm-wm/docs/configure-siem-settings).

    Ensure that when you add the AWS S3 bucket in the PMC and set the SIEM settings, you select **ECS - Elastic Common Schema** as the **SIEM Format**.
2.  Configure BeyondTrust logs collection with Cortex using an [Amazon S3 data collector for generic data](../../amazon/amazon-s3/ingest-generic-logs-from-amazon-s3.md).

    Ensure your Amazon S3 data collector is configured with the following settings.

    * **Log Type:** Select **Generic** to configure your log collection to receive generic logs from Amazon S3.
    *   **Log Format:** Select the log format type as **Beyondtrust Cloud ECS**.

        **Note**
For a **Log Format** set to **Beyondtrust Cloud ECS**, the following fields are automatically set and not configurable.

- **Vendor: Beyondtrust**

- **Product: Privilege Management**

- **Compression: Uncompressed**

3. After Cortex begins receiving data from BeyondTrust Privilege Management Cloud, you can use XQL Search to search your logs using the `beyondtrust_privilege_management_raw` dataset that you configured when setting up your Amazon S3 data collector.
