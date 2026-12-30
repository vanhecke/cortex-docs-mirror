# Set up agent settings profiles

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-xsiam
Summary: Configure Cortex XDR agent settings profiles for endpoint communication, upgrades, and protection behavior in Cortex XSIAM.
Part: 4 of 6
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
14. Configure **Network Location Configuration** for your Cortex XDR agents. If you configure host firewall rules in your network, you must:

    * Enable **Network Location Configuration Action Mode**, so that Cortex XSIAM can test the network location of your device.
    * Configure your network's DNS name and its internal IP address.

    If the Cortex XDR agent detects a network change on the endpoint, the agent triggers the device location test and re-calculates the policy according to the new location.

- Action Mode: Enabled
- Disabled
 | When **Enabled**, a domain controller (DC) test checks whether the device is connected to the internal network or not. If the device is connected to the internal network, it is determined to be in the organization. If the DC test fails or returns an external domain, Cortex XSIAM performs a DNS connectivity test.                        |
    | DNS Name    | Your network's DNS name                    | The Cortex XDR agent tests network location by submitting a Domain Name Server (DNS) name that is known only to the internal network. If the DNS returns the pre-configured internal IP address, the device is determined to be within the organization. If the DNS IP address cannot be resolved, the device is deemed to be located elsewhere. |
    | IP Address  | Your network's DNS internal IP address     | Enter the internal DNS IP address to be used by the DNS test.                                                                                                                                                                                                                                                                                    |
15. Define **Agent Proxy Settings**.

    Select whether to **Enable** or **Disable** **Direct Server Access** for the agent when connected using a proxy.
16. Configure **Agent Certificates**. For improved security, enforce the use of the root CA that is provided by Palo Alto Networks rather than on the local machine.

- Certificate Enforcement: Enabled
- Disabled
- Disabled (Notify)
 | When enabled, certificate enforcement is enabled.
&gt; **Note:**
&gt; If the Cortex XDR agent is initially unable to communicate without the local store, enforcement is not enabled and the agent will show as partially protected.
When set to **Disabled (Notify)**, Cortex XDR agents with this policy will trigger a banner in the server to notify customers about potential risk, and will direct them to change the certificate and the setting. The **Last Certificate Enforcement Fallback** column of the **All Endpoints** table is updated, and management audit logs related to the local store fallback are received by the server.
When set to **Disabled**, Cortex XDR agents with this policy will trigger a banner in the server to notify customers about potential risk, and will direct them to change the certificate and the setting. The **Last Certificate Enforcement Fallback** column of the **All Endpoints** table is not updated, and no management audit logs related to the local store fallback are received by the server.
 |
17. Configure **Agentic Endpoint Security (AES)** to secure the non-binary endpoint attack surface, including AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages such as npm and pip. The Cortex XDR agent discovers agentic software running on the endpoint and remediates risks based on your AES policy. To learn more, or for information about AES policies, discovered agentic software, and remediating findings, see [Agentic Endpoint Security with Koi](https://docs.koi.ai/).

    &gt; **Note:**
&gt; License TypeRequires the standalone Agentic Endpoint Security (AES) license, with the Cortex AES tenant paired with your Cortex XSIAM tenant. Legacy tenants are not supported.

- AES run-mode: Enabled
- Disabled (default)
- AES only (Deprecated)
 | Configure the integration run-mode for the Agentic Endpoint Security (AES) module in Cortex XSIAM. Changes take effect on each endpoint at its next check-in.**Enabled**. The AES module runs on the endpoint, in addition to the other Cortex XDR agent capabilities.**Disabled** (default). AES is not active on the endpoint. If you change the run-mode from Enabled to Disabled, the Cortex XDR agent runs the AES uninstall scripts on next check-in to remove AES-related persistent data and local artifacts from the endpoint. AES data already collected and sent to your AES tenant is retained on the AES side and is not affected by the endpoint cleanup.**AES only (Deprecated)**. Available only on Cortex XDR agent 9.3.
 |

    &gt; **Warning:**
&gt; **AES only** is deprecated and falls back to **Disabled** on Cortex XDR agent 9.4 and later. To keep running AES on these agents, select **Enabled**.

18. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

**Linux**

To see which of these settings are available on the **Cloud Optimized** tab, see [Settings by agent type](#settings-by-agent-type).

1. Add a new profile and define basic settings.
   1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

   2. Select the **Linux** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name** for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2. In **Disk Space**, configure the **disk quota** to allot for Cortex XDR agent logs. Specify a value in MB from 100 to 10,000 (default is 5,000).
3.  Customize **Agent Security** settings. By default, the Cortex XDR agent protects all agent components. However, you can configure protection with more granularity for Cortex XDR agent services, processes, files, registry values, and tampering protection.

    Customize the following options:

    &gt; **Note:**
&gt; When protection is enabled, access to services, processes, files, and registry values will be read-only.

- Termination Protection: Enabled
- Disabled
 | Protects against stopping agent services. When this protection is enabled, agent services do not accept operating system stop requests. |
    | Debugging Protection   | - Enabled
- Disabled
 | Prevents external processes from attaching a debugger or tracer to agent processes.                                                     |
    | Memory Protection      | - Enabled
- Disabled
 | Blocks other processes from reading or inspecting agent process memory and state.                                                       |
    | Resource Protection    | - Enabled
- Disabled
 | Protects operating system resources used by the Cortex XDR agent.                                                                       |
    | File Write Protection  | - Enabled
- Disabled
 | Prevents tampering with agent files and directories, including deleting, replacing, renaming, moving, or writing them.                  |
    | File Read Protection   | - Enabled
- Disabled
 | Prevents attempts to read agent files and identity material.                                                                            |
4.  For **Uninstall Password**, configure an uninstall password.

    Define and confirm an encrypted password that the user must specify to uninstall the Cortex XDR agent. The uninstall password, also known as the supervisor password, is also used to protect against tampering attempts using Cytool commands. The password must contain:

    * 15 to 32 characters
    * At least one of each of the following:
      * Lower-case letter
      * Upper-case letter
      * Number
      * Special character: _!@#%_
5.  Configure **Issues Data** collection options.

    When the Cortex XDR agent generates issues for process-related activity on the endpoint, the agent collects the contents of memory and other data about the event, in what is known as an issue data dump file. You can configure the Cortex XDR agent to automatically upload issue data dump files to Cortex XSIAM.

- Issue Data Dump File Size: Small
- Medium
- Full
 | The **Full** option creates the largest and most complete set of information.                            |
    | Automatically Upload Issue Data Dump File | - Enabled
- Disabled
          | During event investigation, if automatic upload was disabled, you can still manually retrieve this data. |
6.  &gt; **Note:**
&gt; NoticeRequires a Cortex XDR Pro per Endpoint license. When you enable this feature, a Cortex XDR Pro per Endpoint license is consumed.

    Enable **XDR Pro Endpoint Capabilities**, and then configure the capabilities required by your organization. The Cortex XDR Pro features are hidden until you enable this option.

- Monitor and Collect Enhanced Endpoint Data: Enabled
- Disabled
 | By default, the Cortex XDR agent collects information about events that occur on the endpoint. If you enable Behavioral Threat Protection in a Malware security profile, the Cortex XDR agent also collects information about all active file, process, network, and registry activity on an endpoint. When you enable the Cortex XDR agent to monitor and collect enhanced endpoint data, Cortex XSIAM shares the detailed endpoint information with other Cortex apps. The information can help to provide the endpoint context when a security event occurs, so that you can gain insight into the overall event scope during an investigation. The event scope includes all activities that took place during an attack, the endpoints that were involved, and the damage caused. When disabled, the Cortex XDR agent will not share endpoint activity logs. |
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
7.  Configure **XDR Cloud** for hosts running on cloud platforms. By default (auto-detect mode), the agent detects whether an endpoint is a cloud-based (container) installation or a permanent installation, and uses license allocation accordingly.

- XDR Cloud: Auto-detect
- Enabled
 | If you set this to **Enabled** in the profile, any agent using this profile will be treated as if it is a cloud-based agent for licensing purposes. |
8.  Configure **Response Actions** for specific applications or processes, using an Allow list.

    If you need to isolate an endpoint, but want to allow access for a specific application or process, add it to the **Network Isolation Allow List**. Keep the following considerations in mind:

    * When you add a specific application to your allow list from network isolation, the Cortex XDR agent continues to block some internal system processes. This is because some applications, for example, ping.exe, can use other processes to facilitate network communication. As a result, if the Cortex XDR agent continues to block an application you included in your allow list, you may need to perform additional network monitoring to determine the process that facilitates the communication, and then add that process to the allow list.

    1. Click **Add** to add an entry to the allow list.
    2. Specify the Process Path that you want to allow, and the IPv4 or IPv6 address of the endpoint. Use the **`*`** wildcard on either side to match any process or IP address. For example, specify **`*`** as the process path and an IP address to allow any process to run on the isolated endpoint with that IP address. Conversely, specify **`*`** as the IP address and a specific process path to allow the process to run on any isolated endpoint that receives this profile.
    3. Click the check mark.
9. Configure settings to automatically **Revert Endpoint Isolation** of an agent. When this feature is enabled, agent isolation will be cancelled when a connection with the managing server is lost for the defined continuous period of time.
   1. Either keep the recommended default setting (**Enabled**), or change it by selecting **Disabled** in the **Revert Isolation** field.
   2. Set a time unit and enter the number of hours or days. We recommend 24 hours (default).
10. Configure the method used to update content on your endpoints.

    &gt; **Warning:**
&gt; WarningIf you disable or delay automatic content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; Note- If you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex XSIAM, and then disables content updates on the endpoint.
&gt; - When you add a Cortex XDR agent to an endpoint group with a disabled content auto-upgrades policy, the policy is applied to the added agent as well.

