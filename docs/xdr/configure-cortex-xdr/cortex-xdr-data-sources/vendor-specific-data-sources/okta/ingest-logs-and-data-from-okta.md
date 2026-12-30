# Ingest logs and data from Okta

Path: Cortex XDR Documentation > Configure Cortex XDR > Cortex XDR Data Sources and Connectors > Vendor-specific data sources and connectors > Okta > Ingest logs and data from Okta
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/okta/ingest-logs-and-data-from-okta
Products: cortex-xdr
Summary: Ingest Okta logs and data into Cortex XDR.
> **Warning:** ### Important
>
> **Warning:** This collection method is labeled as **Okta (Deprecated)** in the tenant, but it is in the deprecating soon phase. While you can still create and use instances of this collector, we strongly recommend using the [Okta connector](okta-connector.md) for all new instances to ensure long-term support and access to modern authentication methods.
>
> **Warning:** The settings from this deprecating soon collector have been migrated to the Okta connector as follows:
>
> **Warning:** * **Collect Logs** settings are under the **Log Collection** capability in the wizard.
> * **Collect Configuration** settings are under the **Fetch Assets** capability in the wizard.

### Product availability and licensing

The options available in the UI depend on your specific product license:

****Collect Logs****
- Cloud Posture Security: Enabled
- Cloud Runtime Security: Enabled with Data Collection add-on
- Cortex XDR Cloud: Enabled with Data Collection add-on
- Cortex XSIAM NG SIEM, Cortex XSIAM Enterprise, and Cortex XSIAM Premium: Enabled
- Cortex XSIAM Enterprise Plus: Enabled

****Collect Configuration****
- Cloud Posture Security: Enabled
- Cloud Runtime Security: Enabled
- Cortex XDR Cloud: Enabled with Cloud Posture Security or Cloud Runtime Security add-on
- Cortex XSIAM NG SIEM, Cortex XSIAM Enterprise, and Cortex XSIAM Premium: Enabled with Cloud Posture Security or Cloud Runtime Security add-on
- Cortex XSIAM Enterprise Plus: Disabled

> **Warning:** **Prerequisite**
>
> **Warning:** **Administrator privileges**: Your Okta user must have a role capable of creating API tokens, such as Read-only Administrator, Super Administrator, or Organization Administrator. For more information, see the [Okta Administrators Documentation](https://help.okta.com/en-us/Content/Topics/Security/Administrators.htm?cshid=ext_Security_Administrators).

To receive logs and configuration data from Okta, configure the **Data Sources & Integrations** settings in Cortex XDR. Once enabled, the system immediately begins ingesting activity logs activity logs and identity configuration metadata, according to your configuration settings.

Activity logs are searchable in the `okta_sso_raw` dataset and normalized to `xdr_data` or `saas_audit_logs`.

### API rate limits and monitoring

The Okta API enforces concurrent rate limits. To prevent service disruption:

* The Okta data collector includes a mechanism that automatically reduces the amount of requests whenever an error is received from the Okta API indicating that too many requests have already been sent.
* To ensure you are notified when this occurs, an alert is displayed in the **Notification Area** and a record is added to the **Management Audit Logs**.

### How to configure the Okta collection?

#### Step 1: Configure Okta for integration

Perform these steps in your Okta Admin Console to prepare for the connection.

1. Identify your Okta Domain:
   1. From the Okta Dashboard, click the down arrow under your name in the top-right corner.
   2. Copy the Org URL, such as `https://example.okta.com`, and save it for the **Okta Domain** field in Cortex XDR.

For more information, see the [Okta Documentation](https://developer.okta.com/docs/guides/find-your-domain/findorg/).

2. Obtain your authentication token in Okta:
   1. Select **Security → API → Tokens**, and click **Create token**.
   2. Set the following parameters for the token:
      * **What do you want your token to be named?**: Specify the name for your token, which is used for tracking API calls.
      * **API calls made with this token must originate from**: Select **Any IP**.
   3. Click **Create token**. You may need to login to Okta again using your MFA administrator credentials.
   4. Your token is successfully created. Copy the **Token Value** and record it immediately. You will need this for the **TOKEN** field in Cortex XDR. Once you close the dialog box by clicking **Ok, got it**, you won't be able to access the token again and will have to create a new one if you didn't record it.

#### Step 2: Configure the Okta Collector in Cortex XDR

1. Select **Settings → Data Sources & Integrations**.
2. On the **Data Sources & Integrations** page, click **+ Add New**, search for **Okta**, then hover over it and click **Add**.
3. Integrate the Okta authentication service with Cortex XDR:
   1. Enter the **Okta Domain (Org URL)** and **Token** obtained in Step 1.
   2. **Collect Logs**: Select this option to ingest activity logs.
   3. **(Optional) Define an Event Filter** to configure collection for events of your choosing.
      * All events are collected by default unless you define an Okta API Filter expression, such as `filter=eventType eq “user.session.start”`.
      * For Okta information to be woven into authentication stories, `“user.authentication.sso”` events must be collected.
   4. **Collect Configuration**: Depending on your license (see the [licensing table above](#product-availability-and-licensing)), this option may be available. Select this option to provide deep visibility into identities and permissions, offering comprehensive insights into users, user groups, and applications. It specifically highlights the permissions granted to Okta users in cloud environments, centralizing group memberships to secure your identity landscape.
   5. Test the connection.
   6. Click **Enable**.

#### Step 3. Accessing the data

Data is routed differently depending on which collection option is enabled:

* Activity Data (using **Collect Logs**)
  * **XQL**: Searchable using the `okta_sso_raw` dataset.
  * **Normalization**: Depending on the event type, data is normalized to either `xdr_data` or `saas_audit_logs` datasets.
  * **Enabled with a Cloud Posture Security or Cloud Runtime Security add-on**: Searchable using advanced Identity Security queries using Cortex Query Language (XQL). For more information, see [Perform advanced Identity Security investigations using XQL](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-identity-security/perform-advanced-identity-security-investigations-using-xql).
* Configuration data (using **Collect Configuration**) enabled with a Cloud Posture Security or Cloud Runtime Security add-on:
  * **Identity inventory**: Access the data in the Identity Asset Inventory within the Cortex Cloud Identity Security module (**Identity Security** → **Identity Asset Inventory**).
  * **XQL**: Use the following dataset for CIEM (Cloud Infrastructure Entitlements Management) visibility: `ciem_permissions_with_last_access`
