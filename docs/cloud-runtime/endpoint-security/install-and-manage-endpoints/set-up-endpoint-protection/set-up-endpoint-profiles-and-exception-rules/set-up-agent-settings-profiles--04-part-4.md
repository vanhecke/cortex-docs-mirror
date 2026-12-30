# Set up agent settings profiles

Path: Cortex Cloud Runtime Security > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-cloud-runtime, cortex-cloud
Part: 4 of 5
- Select all: Selected
- Clear
                                                                                                            | When selected, all download source options are enabled.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | P2P        | - 33221 (default port)
- custom port
                                                                                          | Cortex Cloud deploys serverless peer-to-peer distribution to Cortex XDR agents in your LAN network by default. Within the six hour randomization window during which the Cortex XDR agent attempts to retrieve the new version, it will broadcast its peer agents on the same subnet twice: once within the first hour, and once again during the following five hours. If the agent did not retrieve the files from other agents in both queries, it will proceed to the next download source defined in your profile.
To enable P2P, you must enable UDP and TCP over the port specified for **P2P Port**. By default, Cortex Cloud uses port 33221. You can change the port number, if required by your organization.
               |
    | Broker VM  | - Select all
- Brokers
- Clusters
(only Broker VMs that are connected and configured for caching can be selected)
 | (Requires Broker VM 12.0 and later)
If you have a Palo Alto Networks Broker VM in your network, you can leverage the Local Agent Settings applet to cache release upgrades and content updates. When the Broker VM is enabled and configured appropriately (refer to Activate the Local Agent Settings) , it retrieves the latest installers and content every 6 hours. The Broker VM stores them for a 24-hour retention period since an agent last asked for them.
If the files are not available on the Broker VM at the time of the request, the agent proceeds to download the files directly from the Cortex Cloud server.
When you select multiple Broker VMs, the agent chooses a Broker VM randomly for each download request.
 |
14. Configure **Network Location Configuration** for your Cortex XDR agents. If you configure host firewall rules in your network, you must:

    * Enable **Network Location Configuration Action Mode**, so that Cortex Cloud can test the network location of your device.
    * Configure your network's DNS name and its internal IP address.

    If the Cortex XDR agent detects a network change on the endpoint, the agent triggers the device location test and re-calculates the policy according to the new location.

- Action Mode: Enabled
- Disabled
 | When **Enabled**, a domain controller (DC) test checks whether the device is connected to the internal network or not. If the device is connected to the internal network, it is determined to be in the organization. If the DC test fails or returns an external domain, Cortex Cloud performs a DNS connectivity test.                        |
    | DNS Name    | Your network's DNS name                    | The Cortex XDR agent tests network location by submitting a Domain Name Server (DNS) name that is known only to the internal network. If the DNS returns the pre-configured internal IP address, the device is determined to be within the organization. If the DNS IP address cannot be resolved, the device is deemed to be located elsewhere. |
    | IP Address  | Your network's DNS internal IP address     | Enter the internal DNS IP address to be used by the DNS test.                                                                                                                                                                                                                                                                                    |
15. Define **Agent Proxy Settings**.

    Select whether to **Enable** or **Disable** **Direct Server Access** for the agent when connected using a proxy.
16. Configure **Agent Certificates**. For improved security, enforce the use of root CA that is provided by Palo Alto Networks rather than on the local machine.

- Certificate Enforcement: Enabled
- Disabled
- Disabled (Notify)
 | When enabled, certificate enforcement is enabled.
&gt; **Note:**
&gt; If the Cortex XDR agent is initially unable to communicate without the local store, enforcement is not enabled and the agent will show as partially protected.
When set to **Disabled (Notify)**, Cortex XDR agents with this policy will trigger a banner in the server to notify customers about potential risk, and will direct them to change the certificate and the setting. The **Last Certificate Enforcement Fallback** column of the **All Endpoints** table is updated, and management audit logs related to the local store fallback are received by the server.
When set to **Disabled**, Cortex XDR agents with this policy will trigger a banner in the server to notify customers about potential risk, and will direct them to change the certificate and the setting. The **Last Certificate Enforcement Fallback** column of the **All Endpoints** table is not updated, and no management audit logs related to the local store fallback are received by the server.
 |
17. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

**Linux**

To see which of these settings are on the **Cloud Optimized** tab, see [Settings by agent type](#settings-by-agent-type).

1. Add a new profile and define basic settings.
   1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

   2. Select the **Linux** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name** for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2. For **Disk Quota**, configure the amount of disk space to allot for Cortex XDR agent logs. Specify a value in MB from 100 to 10,000 (default is 5,000).
3.  Configure **Issues Data** collection options.

    When the Cortex XDR agent generates issues for process-related activity on the endpoint, the agent collects the contents of memory and other data about the event, in what is known as an issue data dump file. You can configure the Cortex XDR agent to automatically upload issue data dump files to Cortex Cloud.

- Issue Data Dump File Size: Small
- Medium
- Full
 | The **Full** option creates the largest and most complete set of information.                            |
    | Automatically Upload Issue Data Dump File | - Enabled
- Disabled
          | During event investigation, if automatic upload was disabled, you can still manually retrieve this data. |
4.  &gt; **Note:**
&gt; NoticeRequires a Cortex Cloud Pro per Endpoint license. When you enable this feature, a Cortex Cloud Pro per Endpoint license is consumed.

    Enable **XDR Pro Endpoint Capabilities**, and then configure the capabilities required by your organization. The Cortex Cloud Pro features are hidden until you enable this option.

- Monitor and Collect Enhanced Endpoint Data: Enabled
- Disabled
 | By default, the Cortex XDR agent collects information about events that occur on the endpoint. If you enable Behavioral Threat Protection in a Malware security profile, the Cortex XDR agent also collects information about all active file, process, network, and registry activity on an endpoint. When you enable the Cortex XDR agent to monitor and collect enhanced endpoint data, Cortex Cloud shares the detailed endpoint information with other Cortex apps. The information can help to provide the endpoint context when a security event occurs, so that you can gain insight into the overall event scope during an investigation. The event scope includes all activities that took place during an attack, the endpoints that were involved, and the damage caused. When disabled, the Cortex XDR agent will not share endpoint activity logs. |
    | Enable Host Insights Capabilities          | - Enabled
- Disabled
 | &gt; **Note:**
&gt; **Notice**
&gt; Requires Host Insights add-on
When enabled, the various host insight capabilities can be configured.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
    | Endpoint Information Collection            | - Enabled
- Disabled
 | When enabled, the Cortex XDR agent collects Host Inventory information such as users, groups, services, drivers, hardware, and network shares, as well as information about applications installed on the endpoint, including CVE and installed KBs for Vulnerability Assessment.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
    | Enable Compliance Collection               | - Enabled
- Disabled
 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
5.  Configure **XDR Cloud** for hosts running on cloud platforms. By default (auto-detect mode), the agent detects whether an endpoint is a cloud-based (container) installation or a permanent installation, and uses license allocation accordingly.

- XDR Cloud: Auto-detect
- Enabled
 | If you set this to **Enabled** in the profile, any agent using this profile will be treated as if it is a cloud-based agent for licensing purposes. |
6.  Configure **Response Actions** for specific applications or processes, using an Allow list.

    If you need to isolate an endpoint, but want to allow access for a specific application or process, add it to the **Network Isolation Allow List**. Keep the following considerations in mind:

    * When you add a specific application to your allow list from network isolation, the Cortex XDR agent continues to block some internal system processes. This is because some applications, for example, ping.exe, can use other processes to facilitate network communication. As a result, if the Cortex XDR agent continues to block an application you included in your allow list, you may need to perform additional network monitoring to determine the process that facilitates the communication, and then add that process to the allow list.

    1. Click **Add** to add an entry to the allow list.
    2. Specify the Process Path that you want to allow, and the IPv4 or IPv6 address of the endpoint. Use the **`*`** wildcard on either side to match any process or IP address. For example, specify **`*`** as the process path and an IP address to allow any process to run on the isolated endpoint with that IP address. Conversely, specify **`*`** as the IP address and a specific process path to allow the process to run on any isolated endpoint that receives this profile.
    3. Click the check mark.
7. Configure settings to automatically **Revert Endpoint Isolation** of an agent. When this feature is enabled, agent isolation will be cancelled when a connection with the managing server is lost for the defined continuous period of time.
   1. Either keep the recommended default setting (**Enabled**), or change it by selecting **Disabled** in the **Revert Isolation** field.
   2. Set a time unit and enter the number of hours or days. We recommend 24 hours (default).
8.  Configure the method used to update content on your endpoints.

    &gt; **Warning:**
&gt; WarningIf you disable or delay automatic-content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; Note- If you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex Cloud, and then disables content updates on the endpoint.
&gt; - When you add a Cortex XDR agent to an endpoint group with a disabled content auto-upgrades policy, the policy is applied to the added agent as well.

- Content Auto-update: Enabled (default)
- Disabled
 | By default, the Cortex XDR agent always retrieves the most updated content and deploys it on the endpoint, to ensure that it is always protected with the latest security measures.
If you disable content updates, the agent stops retrieving them from the Cortex Cloud tenant, and keeps working with the current content on the endpoint.
                 |
    | Staging Content     | - Enabled
- Disabled (default)
 | Enable users to deploy agent staging content on selected test environments. Staging content is released before production content, allowing for early evaluation of the latest content update.                                                                                                                                                                             |
    | Content Rollout     | - Immediately
- Delayed
        | The Cortex XDR agent can retrieve content updates immediately as they are available, or after a pre-configured delay period. When you delay content updates, the Cortex XDR agent will retrieve the content according to the configured delay. For example, if you configure a delay period of two days, the agent will not use any content released in the last 48 hours. |
9.  Agent Auto-Upgrade is disabled by default. Before enabling Auto-Update for Cortex XDR agents, make sure to consult with all relevant stakeholders in your organization.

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
 | For **One release before the latest one**, Cortex Cloud upgrades the agent to the previous release before the latest, including maintenance releases. Major releases are numbered X.X, such as release 8.0, or 8.2. Maintenance releases are numbered X.X.X, such as release 8.2.2.
For **Only maintenance releases in a specific version**, select the required release version.
                                                                                                                |
    | Upgrade Rollout         | - Immediate
- Delayed
                                                                                                                                | For **Delayed**, set the delay period (number of days) to wait after the version release before upgrading endpoints. Choose a value between 7 and 45.
To control the agent auto upgrade scheduler and number of parallel upgrades in your network, configure Global Agent Settings.
&gt; **Note:**
&gt; The delay timer starts from the date of the target agent version's availability in the tenant.
 |
10. Specify a **Download Source**, or multiple sources, from which Cortex XDR agent retrieves agent and content updates. The options provided help you to reduce external network bandwidth loads during updates. When all sources are selected, the download sources are prioritized in the following order: P2P &gt; Broker VM &gt; Cortex Cloud Server.

    To ensure your agents remain protected, the **Cortex Server** download source is always enabled to allow all Cortex XDR agents in your network to retrieve the content directly from the Cortex Cloud server on their following heartbeat.

    &gt; **Note:**
&gt; NoteLimitations in the content download process:
&gt; - When you install the Cortex XDR agent, the agent retrieves the latest content update version available. A freshly installed agent can take between five to ten minutes (depending on your network and content update settings) to retrieve the content for the first time. During this time, your endpoint is not protected.
&gt; - When you upgrade a Cortex XDR agent to a newer Cortex XDR agent version, if the new agent cannot use the content version running on the endpoint, the new content update will start within one minute in P2P, and within five minutes from Cortex XSIAM.

