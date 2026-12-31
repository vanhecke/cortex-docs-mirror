# Upgrade Cortex XDR agents
> Upgrade Cortex XDR agents with Cortex to maintain endpoint protection.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/upgrade-cortex-xdr-agents, cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/upgrade-cortex-xdr-agents, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/upgrade-cortex-xdr-agents

You can upgrade the Cortex XDR agent software by using the appropriate method for the endpoint operating system.

After you install the Cortex XDR agent and the agent registers with Cortex, you can upgrade the Cortex XDR agent software using a method supported by the endpoint platform:

* **Android:** Upgrade the app directly from the Google Play Store or push the app to your endpoints from an endpoint management system such as AirWatch.
* **iOS:** Upgrade the app directly from the Apple App Store (agent version 8.6 or later), or push the app to your endpoints from an endpoint management system.
* **Windows, Mac, or Linux:** Create new installation packages and push the Cortex XDR agent package to up to 5,000 endpoints from Cortex.

**Warning:**
**Important:**

The following list includes important points to take into account when upgrading the Cortex XDR agent:

* Review the recommended guidelines for keeping Cortex XDR agents and content updated. Read more here.
* You cannot upgrade the Cortex XDR agent on VDI endpoints or a Golden Image.
* You must reinstall (uninstall and install again) the relevant agent version on the Golden Image,
* Installing a Golden Image for the Citrix App Layering environment must be performed on OS layer only.
* Every new agent version installation must be performed on OS layer's version where the agent was not previously installed. There is no possibility to reinstall agent on the Golden Image for the Citrix App Layering environment.
* You cannot enable auto-upgrade for Mobile, VDI, and TS installations.

[only XSIAM]

**Danger:**
**Warning:**
You must ensure that the System Extensions were approved on the endpoint. Otherwise, if the extensions were not approved, after the upgrade the extensions remain on the endpoint without any option to remove them, which could cause the agent to display unexpected behavior. To check whether the extensions were approved, you can either verify that the endpoint is in Fully Protected state in Cortex XSIAM, or execute the following command line on the endpoint to list the extensions: `systemextensionsctl list`. If you need to approve the extensions, follow the workflow explained in the Cortex XDR agent administration guide for approving System Extensions.

[/only]

[only XDR CLOUD-RT]

**Danger:**
**Warning:**
You must ensure that the System Extensions were approved on the endpoint. Otherwise, if the extensions were not approved, after the upgrade the extensions remain on the endpoint without any option to remove them which could cause the agent to display unexpected behavior. To check whether the extensions were approved, you can either verify that the endpoint is in Fully Protected state in Cortex, or execute the following command line on the endpoint to list the extensions: `systemextensionsctl list`. If you need to approve the extensions, follow the workflow explained in the Cortex XDR agent administration guide for approving System Extensions.

[/only]

Upgrades are supported using actions that you can initiate from the Action Center or from All Endpoints as described in this workflow.

### How to upgrade Cortex XDR agent software

[only XSIAM CLOUD-RT]

Create an agent installation package for each operating system version for which you want to upgrade the Cortex XDR agent.

[/only]

[only XDR]

1. Create an agent installation package for each operating system version for which you want to upgrade the Cortex XDR agent.

[/only]

Note the installation package names.

[only XSIAM CLOUD-RT]

Select **Inventory → Endpoints → All Endpoints**.

[/only]

[only XDR]

2. Select **Inventory** → **Endpoints** → **All Endpoints**.

[/only]

If needed, filter the list of endpoints. To reduce the number of results, use the endpoint name search and filters Filters at the top of the page.

[only XSIAM CLOUD-RT]

Select the endpoints you want to upgrade.

[/only]

[only XDR]

3. Select the endpoints you want to upgrade.

[/only]

You can also select endpoints running different operating systems to upgrade the agents at the same time.

[only XSIAM CLOUD-RT]

Right-click your selection and select **Endpoint Control → Upgrade Agent Version**.

[/only]

[only XDR]

4. Right-click your selection and select **Endpoint Control** → **Upgrade Agent Version**.

[/only]

For each platform, select the name of the installation package you want to push to the selected endpoints.

You can install the Cortex XDR agent on Linux endpoints using a package manager. If you do not want to use the package manager, clear the option Upgrade to installation by package manager.

When you upgrade an agent on a Linux endpoint that is not using a package manager, Cortex upgrades the installation process by default according to the endpoint Linux distribution.

[only XSIAM XDR]

> **Note:**
>
> The Cortex XDR agent keeps the name of the original installation package after every upgrade.

[/only]

[only CLOUD-RT]

**Note:**
**Note:**
The Cortex XDR agent keeps the name of the original installation package after every upgrade.

[/only]

[only XSIAM CLOUD-RT]

Upgrade.

[/only]

[only XDR]

5. Upgrade.

[/only]

Cortex distributes the installation package to the selected endpoints at the next heartbeat communication with the agent. To monitor the status of the upgrades, go to **Investigation & Response → Response → Action Center**.

[only XSIAM]

From the Action Center, you can also view additional information about the upgrade; right-click the action and select **Additional data**. Whilst the upgrade status is Pending, it can be canceled; right-click the action and select **Cancel Agent Upgrade**.

**Note:**
* It is possible to cancel an upgrade if the Status is Pending. Once the Status is In Progress, the action is already received by the agent locally and cannot be canceled from the management console.
* Custom dashboards that include upgrade status widgets and the All Endpoints page display upgrade status.
* During the upgrade process, the endpoint operating system might request a reboot. However, you do not have to perform the reboot for the Cortex XDR agent upgrade process to complete successfully.
* After you upgrade on an endpoint with Cortex XSIAM Device Control rules, you need to reboot the endpoint for the rules to take effect.

[/only]

[only XDR CLOUD-RT]

From the **Action Center** you can also view additional information about the upgrade; right-click the action and select **Additional data**. Whilst the upgrade status is **Pending**, it can be canceled, right-click the action and select **Cancel Agent Upgrade**.

[/only]

[only XDR]

**Note:**
**Note:**
* It is possible to cancel an upgrade if the Status is Pending. Once the Status is In Progress, the action is already received by the agent locally and cannot be canceled from the management console.
* Custom dashboards that include upgrade status widgets, and the All Endpoints page display upgrade status.
* During the upgrade process, the endpoint operating system might request a reboot. However, you do not have to perform the reboot for the Cortex XDR agent upgrade process to complete successfully.
* After you upgrade on an endpoint with Cortex XDR Device Control rules, you need to reboot the endpoint for the rules to take effect.

[/only]

[only CLOUD-RT]

**Warning:**
**Note:**
* It is possible to cancel an upgrade if the Status is Pending. Once the Status is In Progress, the action is already received by the agent locally and cannot be canceled from the management console.
* Custom dashboards that include upgrade status widgets, and the All Endpoints page display upgrade status.
* During the upgrade process, the endpoint operating system might request a reboot. However, you do not have to perform the reboot for the Cortex XDR agent upgrade process to complete successfully.
* After you upgrade on an endpoint with Cortex Cloud Device Control rules, you need to reboot the endpoint for the rules to take effect.

[/only]
