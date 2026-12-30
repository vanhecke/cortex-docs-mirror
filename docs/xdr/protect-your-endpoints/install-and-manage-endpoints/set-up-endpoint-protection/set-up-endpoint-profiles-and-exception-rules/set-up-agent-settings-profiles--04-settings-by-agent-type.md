# Set up agent settings profiles

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-xdr
Summary: Configure agent settings profiles for Cortex XDR endpoints.
Part: 4 of 4
- Select all: Selected
- Clear
                                                                                                            | When selected, all download source options are enabled.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
    | P2P        | - 33221 (default port)
- custom port
                                                                                          | Cortex XDR deploys serverless peer-to-peer distribution to Cortex XDR agents in your LAN network by default. Within the six hour randomization window during which the Cortex XDR agent attempts to retrieve the new version, it will broadcast its peer agents on the same subnet twice: once within the first hour, and once again during the following five hours. If the agent did not retrieve the files from other agents in both queries, it will proceed to the next download source defined in your profile.
To enable P2P, you must enable UDP and TCP over the port specified for **P2P Port**. By default, Cortex XDR uses port 33221. You can change the port number, if required by your organization.
                 |
    | Broker VM  | - Select all
- Brokers
- Clusters
(only Broker VMs that are connected and configured for caching can be selected)
 | (Requires Broker VM 12.0 and later)
If you have a Palo Alto Networks Broker VM in your network, you can leverage the Local Agent Settings applet to cache release upgrades and content updates. When the Broker VM is enabled and configured appropriately (refer to Activate the Local Agent Settings) , it retrieves the latest installers and content every 6 hours. The Broker VM stores them for a 24-hour retention period since an agent last asked for them.
If the files are not available on the Broker VM at the time of the request, the agent proceeds to download the files directly from the Cortex XDR server.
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

    * Kernel module-based operation, offering synchronous anti-malware protection, event collection from kernel level, and anti-lpe protection
    * User Space Agent: user mode agent, for agents running Linux kernel 5.0.0 or higher, offering synchronous anti-malware and event collection from kernel level
    * Neither of the above. When working in Kernel module-based operation running on an endpoint with an unsupported kernel, or installing with installation flag `--no-km` , or when working in User Space Agent mode on a Linux kernel older than 5.0.0, the agent will run in Asynchronous mode. In such cases, the anti-malware protection is asynchronous, and there is no event collection, no BTP, no EDR and no anti-lpe. This operation mode frequently shows "partially protected" endpoints. To avoid this, you can configure the profile to give preference to Kernel mode, but to switch to User Space Agent mode when the kernel module for an endpoint is not supported by a content update, and switch back when a the kernel module in use is supported in a newer content update.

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
&gt; License TypeRequires the Agentic Endpoint Security (AES) license or the Cortex XDR ONE license. AES is supported on Cortex XDR, Cortex XSIAM, and Cortex AES tenants. Legacy tenants are not supported.

    - AES run-mode: Enabled
- AES run-mode: Disabled (default)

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
&gt; WarningIf you disable or delay automatic-content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; Note- If you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex XDR, and then disables content updates on the endpoint.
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

    When the option **Upload Using Cellular Data** is enabled, the Cortex XDR agent uses cellular data to send unknown apps to the Cortex XDR for inspection. Standard data charges may apply. When this option is disabled, the Cortex XDR agent queues any unknown files and sends them when the endpoint connects to a Wi-Fi network. If configured, the data usage setting on the Android endpoint takes precedence over this configuration.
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

**CaaS**

1. Add a new profile and define basic settings.
   1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

   2. Select the **Caas** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name** for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2. For **Disk Space**, configure the quota of disk space to allot for Cortex XDR agent logs. Specify a value in MB from 100 to 10,000 (default is 5,000).
3.  Configure **Issues Data** collection options.

    When the Cortex XDR agent generates issues for process-related activity on the endpoint, the agent collects the contents of memory and other data about the event, in what is known as an issue data dump file. You can configure the Cortex XDR agent to automatically upload issue data dump files to Cortex XDR.

- Automatically Upload Issue Data Dump File: Enabled
- Disabled
 | During event investigation, if automatic upload was disabled, you can still manually retrieve this data. |
    | Collect Prevention Data                   | - Enabled
- Disabled
 | Enable this option to create the most complete set of information.                                       |
4.  Configure **Content Configuration** to define the method used to update content on your endpoints.

    &gt; **Warning:**
&gt; WarningIf you disable or delay automatic-content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; Note- If you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex XSIAM, and then disables content updates on the endpoint.
&gt; - When you add a Cortex XDR agent to an endpoint group with a disabled content auto-upgrades policy, the policy is applied to the added agent as well.

- Content Auto-update: Enabled (default)
- Disabled
 | By default, the Cortex XDR agent always retrieves the most updated content and deploys it on the endpoint, to ensure that it is always protected with the latest security measures.
If you disable content updates, the agent stops retrieving them from the Cortex XDR tenant, and keeps working with the current content on the endpoint.
                   |
    | Staging Content     | - Enabled
- Disabled (default)
 | Enable users to deploy agent staging content on selected test environments. Staging content is released before production content, allowing for early evaluation of the latest content update.                                                                                                                                                                             |
    | Content Rollout     | - Immediately
- Delayed
        | The Cortex XDR agent can retrieve content updates immediately as they are available, or after a pre-configured delay period. When you delay content updates, the Cortex XDR agent will retrieve the content according to the configured delay. For example, if you configure a delay period of two days, the agent will not use any content released in the last 48 hours. |
5.  Define **Agent Proxy Settings**.

    Select whether to **Enable** or **Disable** **Direct Server Access** for the agent when connected using a proxy.
6.  Activate **Vulnerability Assessment** for periodic scans of running containers to identify known CVEs.

- Active Vulnerability Analysis: Enabled
- Disabled
 |              |
7. To save the profile, click **Create**.

### Settings by agent type

In Agent Settings profiles, each agent applies the settings on the tab for its agent type: Standard agents use the **Standard** tab, Cloud Optimized agents use the **Cloud Optimized** tab (Linux), and Targeted agents use the **Targeted** tab (Windows, macOS, and Linux). **General Information** is above the tabs and applies to all agent types. The Standard tab includes every setting described in the platform sections above.

#### Settings shared by all agent types

You set the following on the **Standard** tab, and they apply to every agent type. The Cloud Optimized and Targeted tabs show them, but you can't change them there.

* Content Configuration
* Agent Auto-Upgrade
* Download Source

#### Cloud Optimized tab (Linux)

On the Cloud Optimized tab, you set **Disk Quota**. Cloud Optimized agents use the **Agent Proxy Settings** from the Standard tab.

#### Targeted tab (Windows, macOS, Linux)

On the Targeted tab, you set the following:

* Disk Quota
* User Interface (macOS)
* Agent Security (Windows and macOS)
* Uninstall Password
* Revert Endpoint Isolation (Linux)
* Local Management (Windows and Linux)
* Agent Proxy Settings
* Agentic Endpoint Security

For each setting, the matching step in the Windows, macOS, or Linux sections describes the options.
