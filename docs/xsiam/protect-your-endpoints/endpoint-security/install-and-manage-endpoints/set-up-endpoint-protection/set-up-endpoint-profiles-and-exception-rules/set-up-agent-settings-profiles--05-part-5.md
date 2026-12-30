# Set up agent settings profiles

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-xsiam
Summary: Configure Cortex XDR agent settings profiles for endpoint communication, upgrades, and protection behavior in Cortex XSIAM.
Part: 5 of 6
- Content Auto-update: Enabled (default)
- Disabled
 | By default, the Cortex XDR agent always retrieves the most updated content and deploys it on the endpoint, to ensure that it is always protected with the latest security measures.
If you disable content updates, the agent stops retrieving them from the Cortex XSIAM tenant, and keeps working with the current content on the endpoint.
                 |
    | Staging Content     | - Enabled
- Disabled (default)
 | Enable users to deploy agent staging content on selected test environments. Staging content is released before production content, allowing for early evaluation of the latest content update.                                                                                                                                                                             |
    | Content Rollout     | - Immediately
- Delayed
        | The Cortex XDR agent can retrieve content updates immediately as they are available, or after a pre-configured delay period. When you delay content updates, the Cortex XDR agent will retrieve the content according to the configured delay. For example, if you configure a delay period of two days, the agent will not use any content released in the last 48 hours. |
11. Agent Auto-Upgrade is disabled by default. Before enabling Auto-Update for Cortex XDR agents, make sure to consult with all relevant stakeholders in your organization.

    &gt; **Note:**
&gt; NoteAutomatic upgrades are not supported with non-persistent VDI and temporary sessions.

    &gt; **Note:**
&gt; NoteAutomatic upgrades are not supported for XDR agents running on K8s.

- Agent Auto-Upgrade: Enabled
- Disabled (Default)
                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
    | Automatic Upgrade Scope | - Latest agent release
- One release before the latest one
- Only maintenance releases
- Only maintenance releases in a specific version
 | For **One release before the latest one**, Cortex XSIAM upgrades the agent to the previous release before the latest, including maintenance releases. Major releases are numbered X.X, such as release 8.0, or 8.2. Maintenance releases are numbered X.X.X, such as release 8.2.2.
For **Only maintenance releases in a specific version**, select the required release version.
                                                                                                                |
    | Upgrade Rollout         | - Immediate
- Delayed
                                                                                                                                | For **Delayed**, set the delay period (number of days) to wait after the version release before upgrading endpoints. Choose a value between 7 and 45.
To control the agent auto upgrade scheduler and number of parallel upgrades in your network, configure Global Agent Settings.
&gt; **Note:**
&gt; The delay timer starts from the date of the target agent version's availability in the tenant.
 |
12. Specify a **Download Source**, or multiple sources, from which the Cortex XDR agent retrieves agent and content updates. The options provided help you to reduce external network bandwidth loads during updates. When all sources are selected, the download sources are prioritized in the following order: P2P &gt; Broker VM &gt; Cortex XSIAM Server.

    To ensure your agents remain protected, the **Cortex Server** download source is always enabled to allow all Cortex XDR agents in your network to retrieve the content directly from the Cortex XSIAM server on their next heartbeat.

    &gt; **Note:**
&gt; NoteLimitations in the content download process:
&gt; - When you install the Cortex XDR agent, the agent retrieves the latest content update version available. A freshly installed agent can take between five and ten minutes (depending on your network and content update settings) to retrieve the content for the first time. During this time, your endpoint is not protected.
&gt; - When you upgrade a Cortex XDR agent to a newer Cortex XDR agent version, if the new agent cannot use the content version running on the endpoint, the new content update will start within one minute in P2P and within five minutes from Cortex XSIAM.

- Select all: Selected
- Clear
                                                                                                            | When selected, all download source options are enabled.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | P2P        | - 33221 (default port)
- custom port
                                                                                          | Cortex XSIAM deploys serverless peer-to-peer distribution to Cortex XDR agents in your LAN network by default. Within the six hour randomization window during which the Cortex XDR agent attempts to retrieve the new version, it will broadcast its peer agents on the same subnet twice: once within the first hour, and once again during the following five hours. If the agent did not retrieve the files from other agents in both queries, it will proceed to the next download source defined in your profile.
To enable P2P, you must enable UDP and TCP over the port specified for **P2P Port**. By default, Cortex XSIAM uses port 33221. You can change the port number, if required by your organization.
               |
    | Broker VM  | - Select all
- Brokers
- Clusters
(only Broker VMs that are connected and configured for caching can be selected)
 | (Requires Broker VM 12.0 and later)
If you have a Palo Alto Networks Broker VM in your network, you can leverage the Local Agent Settings applet to cache release upgrades and content updates. When the Broker VM is enabled and configured appropriately (refer to Activate the Local Agent Settings) , it retrieves the latest installers and content every 6 hours. The Broker VM stores them for a 24-hour retention period since an agent last asked for them.
If the files are not available on the Broker VM at the time of the request, the agent proceeds to download the files directly from the Cortex XSIAM server.
When you select multiple Broker VMs, the agent chooses a Broker VM randomly for each download request.
 |
13. Define **Agent Proxy Settings**.

    Select whether to **Enable** or **Disable** **Direct Server Access** for the agent when connected using a proxy.
14. Configure **Advanced Vulnerability Scanning** for periodic Active Vulnerability Analysis (AVA) scans. This option is only available for tenants that are paired with Prisma Cloud.

- Advanced Vulnerability Scanning: Enabled
- Disabled
 |                                                                                                                                                                                                                                                                                                                                 |
    | Periodic Scan                   | - 24 Hours
- Custom
  | For the default setting, select **24 Hours**.
For other time frames, select **Custom**, and then configure the desired time frame. Where relevant, select the start day and time for the periodic scans. If you select monthly scans, you can also configure a timeout period, in hours.
 |
15. Configure **Agent Operation Mode**. Three modes of operation exist:

    * Kernel module-based operation, offering synchronous anti-malware protection, event collection from kernel level, and anti-LPE protection
    * User Space Agent: user mode agent, for agents running Linux kernel 5.0.0 or higher, offering synchronous anti-malware and event collection from kernel level
    * Neither of the above. When working in Kernel module-based operation running on an endpoint with an unsupported kernel, or installing with the installation flag `--no-km` , or when working in User Space Agent mode on a Linux kernel older than 5.0.0, the agent will run in Asynchronous mode. In such cases, the anti-malware protection is asynchronous, and there is no event collection, no BTP, no EDR, and no anti-lpe. This operation mode frequently shows "partially protected" endpoints. To avoid this, you can configure the profile to give preference to Kernel mode, but to switch to User Space Agent mode when the kernel module for an endpoint is not supported by a content update, and switch back when the kernel module in use is supported in a newer content update.

    Endpoints running the Cortex XDR agent in Kernel mode can now be configured to automatically fall back to User Space Agent mode when a content update does not contain a kernel module for the kernel used by an endpoint.

- Mode: Kernel
- User Space Agent
 | We recommend using **Kernel** mode.
&gt; **Warning:**
&gt; **User Space Agent** mode requires Linux kernel 5.0.0 or higher.
                                                                                                                                                                                                                                                                                                                                                                                               |
    | When Kernel Mode is unavailable, use User Space Mode | - Enabled
- Disabled
        | When Kernel mode is used, to ensure continued full protection when a kernel version is not supported by a content update, select the **Enabled** option.
&gt; **Note:**
&gt; User Space Agent mode requires Linux kernel 5.0.0 or higher. Endpoints running an older Linux kernel version with this fallback enabled, will not start using User Space Agent mode, and will operate asynchronously.
When a newer content update supports the endpoint's kernel module, fallback is canceled, and Kernel mode is automatically resumed.
 |
16. Configure **Agentic Endpoint Security (AES)** to secure the non-binary endpoint attack surface, including AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages such as npm and pip. The Cortex XDR agent discovers agentic software running on the endpoint and remediates risks based on your AES policy. To learn more, or for information about AES policies, discovered agentic software, and remediating findings, see [Agentic Endpoint Security with Koi](https://docs.koi.ai/).

    &gt; **Note:**
&gt; License TypeRequires the standalone Agentic Endpoint Security (AES) license, with the Cortex AES tenant paired with your Cortex XSIAM tenant. Legacy tenants are not supported.

- AES run-mode: Enabled
- Disabled (default)
 | Configure the integration run-mode for the Agentic Endpoint Security (AES) module in Cortex XSIAM. Changes take effect on each endpoint at its next check-in.**Enabled**. The AES module runs on the endpoint, in addition to the other Cortex XDR agent capabilities.**Disabled** (default). AES is not active on the endpoint. If you change the run-mode from Enabled to Disabled, the Cortex XDR agent runs the AES uninstall scripts on next check-in to remove AES-related persistent data and local artifacts from the endpoint. AES data already collected and sent to your AES tenant is retained on the AES side and is not affected by the endpoint cleanup.
 |
17. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

**Android**

1. Add a new profile and define basic settings.
   1. Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.
   2. Select the **Android** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2.  Configure the method used to update content on your endpoints.

    &gt; **Warning:**
&gt; WarningIf you disable or delay automatic content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; Note- If you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex XSIAM, and then disables content updates on the endpoint.
&gt; - When you add a Cortex XDR agent to an endpoint group with a disabled content auto-upgrades policy, the policy is applied to the added agent as well.

- Content Auto-update: Enabled
- Disabled
    | By default, the Cortex XDR agent always retrieves the most updated content and deploys it on the endpoint, to ensure that it is always protected with the latest security measures.
If you disable content updates, the agent stops retrieving them from the Cortex XSIAM tenant, and keeps working with the current content on the endpoint.
                 |
    | Content Rollout     | - Immediately
- Delayed
 | The Cortex XDR agent can retrieve content updates immediately as they are available, or after a pre-configured delay period. When you delay content updates, the Cortex XDR agent will retrieve the content according to the configured delay. For example, if you configure a delay period of two days, the agent will not use any content released in the last 48 hours. |
3.  Configure network usage preferences.

    When the option **Upload Using Cellular Data** is enabled, the Cortex XDR agent uses cellular data to send unknown apps to the Cortex XSIAM for inspection. Standard data charges may apply. When this option is disabled, the Cortex XDR agent queues any unknown files and sends them when the endpoint connects to a Wi-Fi network. If configured, the data usage setting on the Android endpoint takes precedence over this configuration.
4. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

**iOS**

1. Add a new profile and define basic settings.
   1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

   2. Select the **iOS** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2.  Configure the following notifications that can be pushed to the iOS device.

- App Notifications: Enabled
- Disabled
 | Select whether to enable or disable notifications from the app on the iOS device.                                                                                                                                                                                                                                                                                                                                                                      |
    | Jailbreak Detection          | - Enabled
- Disabled
 | Select whether to enable or disable Jailbreak Detection notification to the device.                                                                                                                                                                                                                                                                                                                                                                    |
    | Restart Recommendation       | - Enabled
- Disabled
 | Select whether to enable or disable a reboot notification to the device. An option can be set for a reminder every number of days. The default is 15 days.                                                                                                                                                                                                                                                                                             |
    | Stationary Device Indicators | - Enabled
- Disabled
 | Select whether to enable or disable notifications for stationary iOS devices, such as iPads that are expected to remain in a fixed location. Options include:
- Significant location change
- Unplugged from power
- Low battery. You can configure a threshold for the device's remaining charge level (10% - 90%).
- Significant network change
- Show Stationary Device indication on its home screen
 |
3. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

