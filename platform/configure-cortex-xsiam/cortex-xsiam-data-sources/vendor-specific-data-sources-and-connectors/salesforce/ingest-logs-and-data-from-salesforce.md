# Ingest logs and data from Salesforce
> Ingest Salesforce logs and data into Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/salesforce/ingest-logs-and-data-from-salesforce, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/salesforce/ingest-logs-and-data-from-salesforce, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/salesforce/ingest-logs-and-data-from-salesforce, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/salesforce/ingest-logs-and-data-from-salesforce, data-security-documentation/cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/salesforce/ingest-logs-and-data-from-salesforce

Cortex supports the collection of Salesforce near-real-time (NRT) events, Setup Audit Trail, Content Metadata, Accounts, event log files, and snapshots. This integration improves threat detection accuracy and eliminates duplicate alerts by ensuring critical multi-event alerts are captured in near-real-time rather than relying on hourly or daily log files.

**Collection methods**

The Salesforce data collector utilizes two primary methods for data ingestion:

* Streaming (Default): Collects Salesforce near "Real-Time Events" via streaming or SOQL queries. Events are generated in near-real-time and collected every minute.
  * **Dataset**: `salesforce_realtime_raw`
* Batch (Legacy): Collects Salesforce `EventLogFiles`. Files are generated every hour or 24 hours and collected by Cortex every 30 seconds.
  * **Dataset**: `salesforce_eventlogfile_raw`

**Note:**
Both methods collect the Setup Audit Trail from Salesforce.

**Warning:**
### Important

**Existing customers keep in mind**: Changing your collection method updates the log schema, which will impact existing correlation rules. While it is strongly recommended to use NRT security logs for improved detection, you can keep both methods enabled in parallel during a transition period to ensure continuous protection while you update your rules.

**Existing customers keep in mind**: Changing your collection method updates the log schema, which will impact existing correlation rules. While it is strongly recommended to use NRT security logs for improved detection, you can keep both methods enabled in parallel during a transition period to ensure continuous protection while you update your rules.

**Supported data types**

Cortex collects various data types from Salesforce. Use the table below to understand what is collected and where to find more information.

[only XSIAM CLOUD-PM CLOUD-RT DSPM]

| Data Category | Included Objects / Description | More Information (including permissions and licensing) |
|---|---|---|
| Real-time events | High-speed security events, including:

[/only]

[only XDR]

| Data Category | Included Objects / Description | More Information (including permissions and licensing) |
|---|---|---|
| Real-time events | High-speed security events including:

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

- [ApiAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_apianomalyevent.htm)

- [ApiEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_apieventstream.htm)

- [BulkApiResultEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_bulkapiresultevent.htm)

- [CredentialStuffingEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_credentialstuffingevent.htm)

- [FileEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_fileevent.htm)

- [GuestUserAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_guestuseranomalyevent.htm)

- [IdentityProviderEventStore*](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_identityprovidereventstore.htm)

- [IdentityVerificationEvent*](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_identityverificationevent.htm)

- [LightningUriEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_lightningurieventstream.htm)

- [ListViewEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_listvieweventstream.htm)

- [LoginAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_loginanomalyevent.htm)

- [LoginAsEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_loginaseventstream.htm)

- [LoginEvent](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_loginevent.htm)

- [PermissionSetEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_permissionsetevent.htm)

- [ReportAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_reportanomalyevent.htm)

- [ReportEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_reporteventstream.htm)

- [SessionHijackingEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_sessionhijackingevent.htm)

- [UriEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_urieventstream.htm)

[/only]

[only DSPM]

-  [ApiAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_apianomalyevent.htm)​

- ​[ApiEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_apieventstream.htm)​

- ​[BulkApiResultEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_bulkapiresultevent.htm)​

- ​[CredentialStuffingEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_credentialstuffingevent.htm)​

- ​[FileEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_fileevent.htm)​

- ​[GuestUserAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_guestuseranomalyevent.htm)​

- ​[IdentityProviderEventStore*](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_identityprovidereventstore.htm)​

- ​[IdentityVerificationEvent*](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_identityverificationevent.htm)​

- ​[LightningUriEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_lightningurieventstream.htm)​

- ​[ListViewEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_listvieweventstream.htm)​

- ​[LoginAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_loginanomalyevent.htm)​

- ​[LoginAsEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_loginaseventstream.htm)​

- ​[LoginEvent](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_loginevent.htm)​

- ​[PermissionSetEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_permissionsetevent.htm)​

- ​[ReportAnomalyEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_reportanomalyevent.htm)​

- ​[ReportEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_reporteventstream.htm)​

- ​[SessionHijackingEvent](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_sessionhijackingevent.htm)​

- ​[UriEventStream](https://developer.salesforce.com/docs/atlas.en-us.244.0.platform_events.meta/platform_events/sforce_api_objects_urieventstream.htm)

[/only]

| For more information, see [Real-Time Event Monitoring Objects](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_objects_monitoring.htm). |
| Setup Audit Trail | Tracks recent configuration changes made by administrators. | For more information, see [SetupAuditTrail](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_setupaudittrail.htm). |
| Event log files | Legacy batch logs generated hourly or daily. | For more information, see [EventLogFile](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_eventlogfile.htm). |
| Content metadata | `"Document"`, `"ContentFolder"`, `"Attachment"`, `"ContentDistribution"` | For more information, see [Salesforce Objects](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_list.htm). |
| Accounts | `Account` objects | For more information, see [Salesforce Objects](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_list.htm). |
| Snapshots | `ConnectedApplication`, `PermissionSet`, `Profile`, `Group`, `GroupMember`, `User`, `UserRole`, `TenantSecurityLogin`, `TenantSecurityUserPerm`, `UserAccountTeamMember` | For more information, see [Salesforce Objects](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_list.htm). |

**Warning:**
### Prerequisite

[only XSIAM]

* Cortex XSIAM:
  * To manage collection integration in Cortex XSIAM, requires View/Edit RBAC permissions for Log Collections and Data Sources (under Configurations → Data Collection).
* Salesforce:
  * **Edition**: Professional (with API access), Enterprise, or higher.
  * **Integration user requirements**: To ensure seamless ingestion between Salesforce and Cortex XSIAM, verify that the Salesforce user profile used for data integration meets the following requirements:
    * **API enabled**: The integration user's Profile or assigned Permission Set MUST have the **API Enabled** system permission checked. Without this, no objects can be fetched.
    * **User license status**: Ensure the integration user is **Active** and not locked out. (Required for `TenantSecurityLogin` and `TenantSecurityUserPerm`).
  * **License**: A Salesforce Shield license is required to avoid limited data fetching and errors. For more information, see [Salesforce Shield](https://help.salesforce.com/s/articleView?id=xcloud.shield_learning_map.htm\&type=5).
  * Ensure that
  * To use the client credentials flow required for Salesforce–Cortex XSIAM integration, you must create a connected app for Cortex XSIAM in Salesforce, and configure its OAuth settings and access policies, as described in this procedure. The connected app must be created by a Full System Admin.
  *   Ensure your organization has a Salesforce Shield license.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

* Cortex:
  * To manage collection integration in Cortex, requires View/Edit RBAC permissions for Log Collections and Data Sources (under Configurations → Data Collection).
* Salesforce:
  * **Edition**: Professional (with API access), Enterprise, or higher.
  * **Integration user requirements**: To ensure seamless ingestion between Salesforce and Cortex, verify that the Salesforce user profile used for data integration meets the following requirements:
    * **API enabled**: The integration user's Profile or assigned Permission Set MUST have the **API Enabled** system permission checked. Without this, no objects can be fetched.
    * **User license status**: Ensure the integration user is **Active** and not locked out. (Required for `TenantSecurityLogin` and `TenantSecurityUserPerm`).
  * **License**: A Salesforce Shield license is required to avoid limited data fetching and errors. For more information, see [Salesforce Shield](https://help.salesforce.com/s/articleView?id=xcloud.shield_learning_map.htm\&type=5).
  * To use the client credentials flow required for Salesforce–Cortex integration, you must create a connected app for Cortex in Salesforce, and configure its OAuth settings and access policies, as described in this procedure. The connected app must be created by a Full System Admin.
  *   Ensure your organization has a Salesforce Shield license.

[/only]

      For more information, see [Salesforce Shield](https://help.salesforce.com/s/articleView?id=xcloud.salesforce_shield.htm\&type=5).

      For more information, see [Event Monitoring Introduction](https://trailhead.salesforce.com/content/learn/modules/event_monitoring/event_monitoring_intro).

      Ensure that you have the required licenses. If these prerequisites are not met, fetching of security and NRT event data will be severely limited, and errors will be generated.
  * In Setup → Event Monitoring Settings, ensure that Generate event log files is enabled.
    * In Setup, verify that there are event log files in the Event Log File Browser.
    * In Setup → Permissions Sets, verify that there is a permission set called Event Monitoring.
  * **Near-real-time event settings**: You must manually toggle each desired event, such as `ApiEvent` and `ReportAnomalyEvent`, to Enabled under Setup → Event Monitoring Settings.
  * Legacy Batch access: If collecting `EventLogFiles`, ensure Generate event log files is enabled under Setup → Event Monitoring Settings; in Setup, verify that files exist in the Event Log File Browser, and in Setup → Permissions Sets verify a permission set named Event Monitoring exists.
  *   **Administrative access**: To use the client credentials flow required for the Salesforce and Cortex integration, a Full System Admin (read only) must create an External Client App in Salesforce and configure its OAuth settings and access policies as described in the configuration tasks below.

      For more detailed reference information, see the following:

      * [Create an External Client App](https://help.salesforce.com/s/articleView?id=xcloud.create_a_local_external_client_app.htm\&type=5)
      * [Configure an External Client App for the OAuth 2.0 Client Credentials Flow](https://help.salesforce.com/s/articleView?id=xcloud.configure_client_credentials_flow_for_external_client_apps.htm\&type=5)

      Unlike other data collector setups, in this case, the setup includes obtaining an OAuth 2.0 code from Salesforce, and this code is only valid for 15 minutes. Therefore, make sure that you enable the data collector within 15 minutes of obtaining the authorization code.

### How to configure the Salesforce data source

Perform the following procedures in the order that they appear, below.

**Task 1. Configure Salesforce External Client App**

Salesforce is deprecating "Connected Apps"; it is recommended to use an External Client App.

1. In Salesforce on the **Setup** page, search for **App Manager** and click **New External Client App**.
2. Provide a name (such as `panw_cortex_integration`), and your email address (used to retrieve the **Consumer Key** and **Consumer Secret**).
3. Under **API (enable OAuth settings)**, select **Enable OAuth**.
4. Enter the following **Callback URLs** on separate lines (replacing `{tenant external URL}` with your tenant name):
   * `https://login.salesforce.com/services/oauth2/callback`
   * `https://{tenant external URL}.paloaltonetworks.com/configuration/data-sources`
5. Select these **OAuth Scopes**: `Manage user data via APIs (api)` and `Perform requests at any time (refresh_token, offline_access)`.
6. Enable only these checkboxes after **OAuth Scopes: Require Secret for Web Server Flow**, **Require Secret for Refresh Token Flow**, and **Enable Client Credentials Flow**. For more information, see [Salesforce Client Credentials Flow](https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oauth_client_credentials_flow.htm\&type=5).
7. Click **Save**, then **Continue**.

**Task 2. Retrieve credentials**

Consumer Key will be used for `client_id`, and Consumer Secret will be used for `client_secret` in OAuth 2.0.

1. On the **Setup** page, search for **External Client App Manager**.
2. Find your application (the one that you defined for Cortex), click the arrow button in the last column, and select **Edit Settings**.
3. In the **OAuth Settings** area, click **Consumer Key and Secret**.
4. Go back to the Salesforce **Verify Your Identity** page, paste the code received via email in the `Verification Code` box, and click **Verify**. One of the following will happen:
   * The **Consumer Key** and **Consumer Secret** will be sent to the email address that you configured earlier for the Cortex External Client App.
   * On the Salesforce **External Client App Name** page, the **Consumer Details** area will display the **Consumer Key** and **Consumer Secret**, and you will be able to copy them from here when required in the following procedures.

**Task 3. Configure the refresh token expiration policy**

1. On the **Setup** page, search for **External Client App Manager**.
2. Find your application (the one that you defined for Cortex), click the arrow button in the last column, and select **Edit Policies**.
3. In the **OAuth Policies** area:
   * Under **Plugin Policies - Permitted Users**, select **All users can self-authorize**.
   * Set the refresh token policy to **Expire refresh token if not used for specific time** (recommended). For example, select this option and set it for 7 days.

**Task 4. Configure OAuth 2.0**

Configure the OAuth 2.0 application to call the Salesforce API using `client_id` (**Consumer Key**) and `client_secret` (**Consumer Secret**). For more information, see [Configure an External Client App OAuth 2.0 Client Credentials Flow](https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oauth_client_credentials_flow.htm\&type=5).

**Task 5. Configure Cortex**

1. In Cortex, create a Salesforce data collector instance:
   1. Navigate to **Settings** → **Data Sources & Integrations**.
   2. On the **Data Sources & Integrations** page, click **Add Data Source**, search for and select Salesforce, and click **Connect**.
2. Enter a unique **Name** for the instance, the **Salesforce Domain Name**, and the **Consumer Key** (`client_id`) and the **Consumer Secret** (`client_secret`) credentials obtained earlier in this workflow. For example, the domain could be the API URL from which logs are received, such as `https://MyDomainName.my.salesforce.com/services/data/vXX.X/resource/`.
3.  (Optional) Clear unwanted data types (**Content metadata** (default), **Accounts**, and **Event Log Files**). When these options are cleared, only these data types will be omitted from collection. All other data will be collected as usual.\\

    Selecting **Event Log Files** enables Batch mode instead of near-real-time.

4.  Click **Enable**.

[only XSIAM]

    A popup which redirects you to your Salesforce instance appears, to get OAuth 2.0 authorization credentials and access.

### Note
Click **OK**.
In Salesforce, a new tab appears.

5. Enter your **username** and **password**, and **Log In**.
6.  When you are asked to allow access, select **Allow**.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

    A popup which redirects you to your Salesforce instance appears, to get OAuth 2.0 authorization credentials and access.
5.  Click **OK**.

    In Salesforce, a new tab appears.
6. Enter your **username** and **password**, and **Log In**.
7.  When you are asked to allow access, select **Allow**.

[/only]

    A Salesforce data collection instance is created, and an authorization token is created and returned to Cortex. Data collection begins.

**Task 6. (Optional) Edit or test existing Salesforce collector settings**

You can edit and test an existing collector instance after a successful initial connection between Salesforce and Cortex. Do this by right-clicking and selecting **Edit** for the collector instance. The log collection window will be displayed, where you can make changes or test, by clicking **Test**.

**Warning:**
### Important

If a “connected application” for Cortex data collection already exists, you are not required to migrate to an “External Client App”, but since Connected Applications are deprecated by Salesforce, it is recommended to migrate.

### Troubleshooting

If the authorization token is not created and sent to Cortex after the 15-minute timeout period, an authorization failure error will be returned. To retry:

1. In Cortex, right click the collector instance and select **Edit**.
2. The log collection window will display again, allowing you to edit settings and retry getting the authorization code.
