# VMWare
> Use VMWare data for Cortex Cloud.
Applies to: CLOUD-PM
Other versions: AGENTIX `../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/vmware.md`; CLOUD-PM `../vmware.md`; CLOUD-RT `../vmware~cloud-rt.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/vmware.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/vmware/vmware.md`
src: cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/vmware/vmware

[shared B0049 B0027 B0051]

### How to configure the VMware connector

To access VMware, Cortex Cloud requires the following information, which you will specify during the connection process.

* **API token**: The API token generated for the organization.
* **Organization ID**: Your VMware Cloud Services Organization ID.
* **MFA secret key**: (If MFA is configured for tokens) The MFA secret key for the account.

#### Task 1: Connect to the VMware API

1. Log in to VMware Cloud Services using an account assigned to the **Organization Owner** role.
2. Generate and copy an **API token** for the organization. Configure the API token to the following specifications:
   * Set **Organization Roles** access to **Organization Owner**.
   * Set **Service Roles** to **Skyline Advisor**.
   * Select the **OpenID** scope.
   * (Optional) Select the email preference option to receive notifications when the token is about to expire.
3. Copy your **Organization ID** from your profile.
4. (Optional) Activate MFA for tokens associated with the account and copy the **MFA secret key**.

#### Task 2: Connect VMware to Cortex Cloud

1. In Cortex Cloud, navigate to **Settings** > **Data Sources & Integrations**.
2. Click **+ Add new**.
3. On the **Add Data Sources or Integrations** page, search for **VMware**.
4. Under **Recommended**, hover over the VMware integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a **Name** for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under **Connection**, provide the following:
   * API token
   * Organization ID
   * MFA secret key (if MFA is configured for tokens)
8. Click **Next**.
9. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments. Click **Next**.
10. A confirmation message indicates that VMware is successfully connected. Confirm the **Summary** details and click **Save instance**.
