# Ingest logs and data from Google Workspace

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Vendor-specific data sources and connectors > Google > Google Workspace > Ingest logs and data from Google Workspace
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/google/google-workspace/ingest-logs-and-data-from-google-workspace
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/google/google-workspace/ingest-logs-and-data-from-google-workspace
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-runtime, cortex-cloud
Summary: Collect Google Workspace data with Cortex Cloud.
Part: 2 of 4

### Ingestible data types

Cortex Cloud can ingest the following data types:

* Google Chrome: Chrome browser and Chrome OS events from activity reports.
* Admin Console: Administrator activity events from audit logs.
* Google Chat: Activity events from Chat reports.
* Enterprise Groups: Group activity events from Enterprise Groups reports.
* Login: Information regarding login activity events.
* Rules: Activity events included in Rules activity reports.
* Google drive: Activity events from Google Drive application reports.
* Token: Token activity events from Token application reports.
* User Accounts: Activity events related to user accounts.
* SAML: Activity events included in SAML activity reports.
* Alerts: Alerts retrieved via the Alert Center API.
* Emails: Message details, excluding headers and body content (`payload.body`, `payload.parts`, and `snippet`), via a compliance mailbox to ingest email data (not email reports).

### Required Google APIs

The following Google APIs must be enabled in your Google Cloud project:

* **For all data types except emails**: [Admin SDK API](https://developers.google.com/admin-sdk).
* **For all data types except alerts and emails**: [Admin Reports API](https://developers.google.com/admin-sdk/reports/reference/rest) (part of Admin SDK API). ### Note For all types of data collected via the Admin Reports API, except alerts and emails, the log events are collected with a preset lag time as reported by Google Workspace. For more information on these lag times for the different types of data, see [Google Workspace Data retention and lag times](https://support.google.com/a/answer/7061566?hl=en).
* **Alerts**: [Alert Center API](https://developers.google.com/admin-sdk/alertcenter) (part of Admin SDK API).
* **Emails**: [Gmail API](https://developers.google.com/gmail/api).

### Prerequisite Steps

* **For all data types except emails**: Complete the Google Workspace Reports API Prerequisites to set up the Google Workspace Admin SDK environment. This entails completing the instructions for **Set up the basics** and **Set up a Google API Console project** _without_ activating the Reports API service as this will be explained in greater detail in the task below. For more information on these Google Workspace prerequisite steps, see [Reports API Prerequisites](https://developers.google.com/admin-sdk/reports/v1/guides/prerequisites).
* **For Alerts only**: If you are not configuring other data types, you must still set up a [Cloud Platform project](https://developers.google.com/admin-sdk/alertcenter/quickstart/java) and enable the Alert Center API.
*   **For Google Emails**:

    1. Set up a compliance email account (compliance mailbox) to receive email data.
    2.  Set up a BCC for all incoming and outgoing emails of any user to this compliance account.

        a. Login to the [Admin direct routing URL](https://admin.google.com/ac/apps/gmail/routing) in Google Workspace for the user account that you want to configure.

        b. Double-click Routing, and set the following parameters in the Add setting dialog. \\

        * Routing: Configure the compliance email account that you want to receive a BCC for emails from this user account using the format `BCC TO <compliance email>`. For example, `BCC TO admin@organization.com`.
        * Select Inbound and Outbound to ensure all incoming and outgoing emails are sent.
        * (Optional) To configure another email address to receive a BCC for emails from this account, select Add more recipients in the Also deliver to section, and then click Add.
        * Click Show options, and from the list displayed select Account types to affect → Users.
        * Save your changes.\
          This configuration ensures to forward every message sent to a user account to a defined compliance mailbox. After the Google Workspace data collector ingests the emails, they are deleted from the compliance mailbox to prevent email from building up over time (nothing touches the actual users’ mailboxes). \\

    > **Note:**
> - Spam emails from the compliance email account, and from all other monitored email accounts, are not collected.
> - Any draft emails written in the compliance email account are collected by the Google Workspace data collector, and are then deleted even if the email was never sent.

* **Create a custom role with at least these permissions**: To follow the principle of least privilege, you must create a custom role in the Google Admin Console to ensure the user being impersonated has at least the following permissions:
  1. In the Google Admin Console, select Account → Admin roles.
  2. Click Create new role.
  3. Assign at least the following permissions:
  * Reports: View Reports.
  * Services: Alerts (Full Access).
  4. Assign this custom role to the user account you intend to use for impersonation. Record this user's email address.

