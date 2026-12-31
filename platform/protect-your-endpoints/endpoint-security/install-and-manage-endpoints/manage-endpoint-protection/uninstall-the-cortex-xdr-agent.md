# Uninstall the Cortex XDR agent
> Uninstall Cortex XDR agents from endpoints through Cortex.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../../install-and-manage-endpoints/manage-endpoint-protection/uninstall-the-cortex-xdr-agent.md`
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/uninstall-the-cortex-xdr-agent, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/uninstall-the-cortex-xdr-agent

Uninstall Cortex XDR agent from one or more endpoints at any time using the Action Center, or one-by-one using the All Endpoints page.

[only XSIAM]

If you want to uninstall the Cortex XDR agent from the endpoint, you can do so from the Cortex XSIAM tenant at any time. You can uninstall them from an unlimited number of endpoints in a single bulk action using the Action Center. You can also uninstall each endpoint one-by-one, using the All Endpoints page. Uninstallation of an endpoint triggers the following lifespan flow:

[/only]

[only CLOUD-RT]

If you want to uninstall the Cortex XDR agent from the endpoint, you can do so from the Cortex Cloud tenant at any time. You can uninstall them from an unlimited number of endpoints in a single bulk action using the Action Center. You can also uninstall each endpoint one-by-one, using the All Endpoints page.

### Uninstallation of an endpoint triggers the following lifespan flow:

[/only]

* When you uninstall the agent from the endpoint, the action is immediate. All agent files and protections are removed from the endpoint, leaving the endpoint unprotected.
* The endpoint status changes to Uninstalled , and the license returns immediately to the license pool. After a retention period of 7 days, the agent is deleted from the database and is displayed in Cortex as Endpoint Name - `N/A (Uninstalled)`.
* Data associated with the deleted endpoint is displayed in the Action Center tables and the Causality View for the standard 90-day retention period.
* Issues that already include the endpoint data at the time of the issue creation are not affected.

**Warning:**
**Note:**
* Before upgrading a Cortex XDR agent running on macOS 10.15.4 or later, you must ensure that the System Extensions were approved on the endpoint. Otherwise, if the extensions were not approved, after the upgrade the extensions remain on the endpoint without any option to remove them which could cause the agent to display unexpected behavior. To check whether the extensions were approved, you can verify that the endpoint is in a Fully Protected state in Cortex or execute the following command line on the endpoint to list the extensions: `systemextensionsctl` list. If you need to approve the extensions, follow the workflow explained in the Cortex XDR agent administration guide for approving System Extensions.
* For iOS and Android endpoints, uninstallation will reset account registration and data, but the app itself will remain on the device until removed locally by the user. The endpoint will be disconnected, and the user will no longer be able to connect the app to the tenant account.

### Uninstall endpoints using the Action Center

[only XSIAM]

Go to **Investigation & Response → Response → Action Center**.

[/only]

[only CLOUD-RT]

Log in to Cortex Cloud. Go to Investigation & Response → ResponseAction Center.

[/only]

Click **+ New Action**.

Select **Agent Uninstall**.

Click **Next**.

Select the target endpoints (up to 100) from which you want to uninstall the Cortex XDR agent.

[only XSIAM]

> **Tip:**
>
> If needed, use the filter to filter the list of endpoints by attribute or group name.

[/only]

[only CLOUD-RT]

**Note:**
**Tip:**
If needed, use the filter to filter the list of endpoints by attribute or group name.

[/only]

Click **Next**.

Review the action summary and click **Done** when finished.

To track the status of the uninstallation, return to the **Action Center**.

### Uninstall endpoints using the All Endpoints page

[only XSIAM]

Go to **Inventory → Endpoints → All Endpoints**.

[/only]

[only CLOUD-RT]

Log in to Cortex Cloud. Go to Inventory → Endpoints → All Endpoints.

[/only]

Find and then right-click the agent that you want to uninstall, and select **Endpoint Control → Uninstall Agent**.

In the confirmation dialog box that appears, select **I agree**, and click **OK**.
