# Enable inactive human identity logs on Azure in Cloud Identity Security

Path: Cortex XSIAM Documentation > Cloud Security > Cloud Identity Security > Enable inactive human identity logs on Azure in Cloud Identity Security
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/cortex-cloud-identity-security/enable-inactive-human-identity-logs-on-azure-in-cortex-cloud-identity-security
Products: cortex-xsiam
Summary: Enable Azure inactive human identity logs for Cloud Identity Security in Cortex XSIAM.
> **Note:** Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

To enable inactive human identity logs on the Microsoft Azure platform in Cloud Identity Security, you must first configure diagnostic settings for the **SignInLog** log types. These log types provide information regarding how long human identities have been signed in.

To configure the **SignInLog** log types, do the following:

1. Open the Azure console.
2. Navigate to the **Diagnostic settings** screen.
3. In the **Logs** area, under **Categories**, select the following categories that are related to sign-in logs:
   * **SigninLogs**
   * **NonInteractiveUserSigninLogs**
   * **ServicePrincipalSigninLogs**
   * **ManagedIdentitySigninLogs**
   * **ADFSSigninLogs**
4. Click **Save**.

> **Note:** ### Note
>
> **Note:** For more information, see [Ingest logs from Microsoft Azure Event Hub](../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/azure-event-hub/ingest-logs-from-microsoft-azure-event-hub.md).
