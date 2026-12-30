# Set up agent settings profiles

Path: Cortex Cloud Runtime Security > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-cloud-runtime, cortex-cloud
Part: 2 of 5
|
    | Distributed Network Scan                   | - Enabled
- Disabled
&gt; **Note:**
&gt; To enable access to these options, scroll down to **Network Location Configuration**, and set **Action Mode** to **Enabled**.
 | When enabled, the Cortex XDR agent scans your network using Ping or Nmap to provide updated identifiers of your unmanaged network assets. Ping scans return the IP address, MAC address, Hostname, and Platform, whereas Nmap will scan the most common ports for the IP address, Hostname, Platform, and OS version.
Ping is a lighter scan, that generates icmp requests to peers and does not use external tools. Nmap will make more noise on the network, but the resulting can be better, and also supports operating system detection.
Ping scans are performed in 30 minute intervals. Nmap scans are performed in 60 minute intervals.
The scan is performed according to the subnets detected in each network interface found on the endpoint, and up to a maximum of ~1K IP addresses calculated according to agent_ip/22. For example, an agent with the IP address 121.121.121.121 will be assigned the scan range: 121.121.120.1 - 121.121.123.254 (1024 addresses). Each agent is assigned scan ranges randomly from all the scannable subnets, so the same agent can scan multiple subnets.
The following criteria affect the scan:
- There must be at least two endpoints detected in order to assign a scan.
- **Network Location Configuration** must be enabled.
- Subnet masking settings and service name configurations influence the scan.
- Excluded IP address ranges are not scanned.
1. In the **Network Location Configuration** section, set the **Action Mode** to **Enabled**.
2. In the **Distributed Network Scan** section, set the **Action Mode** to **Enabled**.
3. In **Scan Mode**, select **Nmap** or **Ping**.
&gt; **Note:**
&gt; When using Nmap, the Cortex XDR agent downloads an Nmap driver for the duration of the scan and removes the driver upon completion. If an Nmap scan is in process, Cortex XSIAM identifies the Nmap driver and places any additional scans in a queue.
The scan is performed according to the subnets detected in each network interface found on the endpoint.
4. If you want to exclude IP address ranges, select **Excluded IP Address Ranges**. The IP address ranges are populated from your network configurations.
5. If you selected Nmap, enable or disable **OS Fingerprinting** of the IP address.
Depending on the type of scan you defined, the agent Ping scan takes 30 minutes, and Nmap takes 60 minutes. Following each scan, Cortex Cloud aggregates the IP addresses that were collected, and displays the results in the **Asset Management** table.
 |
9.  Configure **XDR Cloud** for hosts running on cloud platforms. By default (auto-detect mode), the agent detects whether an endpoint is a cloud-based (container) installation or a permanent installation, and uses license allocation accordingly.

- XDR Cloud: Auto-detect
- Enabled
 | If you set this to **Enabled** in the profile, any agent using this profile will be treated as if it is a cloud-based agent for licensing purposes. |
10. Configure **Response Actions** for specific applications or processes, using an Allow list.

    If you need to isolate an endpoint, but want to allow access for a specific application or process, add it to the **Network Isolation Allow List**. Keep the following considerations in mind:

    * When you add a specific application to your allow list from network isolation, the Cortex XDR agent continues to block some internal system processes. This is because some applications, for example, ping.exe, can use other processes to facilitate network communication. As a result, if the Cortex XDR agent continues to block an application you included in your allow list, you may need to perform additional network monitoring to determine the process that facilitates the communication, and then add that process to the allow list.
    * For VDI sessions, use of the network isolation response action can disrupt communication with the VDI host management system, thereby stopping access to the VDI session. Therefore, before using the response action, you must add the VDI processes and corresponding IP addresses to your allow list.

    1. Click **Add** to add an entry to the allow list.
    2. Specify the Process Path that you want to allow, and the IPv4 or IPv6 address of the endpoint. Use the **`*`** wildcard on either side to match any process or IP address. For example, specify **`*`** as the process path and an IP address to allow any process to run on the isolated endpoint with that IP address. Conversely, specify **`*`** as the IP address and a specific process path to allow the process to run on any isolated endpoint that receives this profile.
    3. Click the check mark.
11. Configure **Backup Management** to backup endpoint data.

- Shadowcopy Activation: Enabled
- Disabled
 | When enabled, the Cortex XDR agent automatically turns on the system protection of the endpoint. This ensures that the data is backed up and may be recovered in cases of any security breaches or loss of data. |
    | Disk Space Limitation | Disk space in MB                           | Limits the amount of disk space in MB that can be used for endpoint data backup.                                                                                                                                 |
12. Configure the method used to update content on your endpoints.

    &gt; **Warning:**
&gt; WarningIf you disable or delay automatic-content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; Note- If you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex XSIAM, and then disables content updates on the endpoint.
&gt; - When you add a Cortex XDR agent to an endpoint group with a disabled content auto-upgrades policy, the policy is applied to the added agent as well.

- Content Auto-update: Enabled
- Disabled (default)
 | By default, the Cortex XDR agent always retrieves the most updated content and deploys it on the endpoint, to ensure that it is always protected with the latest security measures.
If you disable content updates, the agent stops retrieving them from the Cortex Cloud tenant, and keeps working with the current content on the endpoint.
                 |
    | Content Staging     | - Enabled
- Disabled (default)
 | Enable users to deploy agent staging content on selected test environments. Staging content is released before production content, allowing for early evaluation of the latest content update.                                                                                                                                                                             |
    | Content Rollout     | - Immediately
- Delayed
        | The Cortex XDR agent can retrieve content updates immediately as they are available, or after a pre-configured delay period. When you delay content updates, the Cortex XDR agent will retrieve the content according to the configured delay. For example, if you configure a delay period of two days, the agent will not use any content released in the last 48 hours. |
13. Agent Auto-Upgrade is disabled by default. Before enabling Auto-Update for Cortex XDR agents, make sure to consult with all relevant stakeholders in your organization.

    &gt; **Note:**
&gt; NoteAutomatic upgrades are not supported with non-persistent VDI and temporary sessions.

- Agent Auto-Upgrade: Enabled
- Disabled (Default)
                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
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
To control the number of parallel upgrades in your network, configure Global Agent Settings.
&gt; **Note:**
&gt; The delay timer starts from the date of the target agent version's availability in the tenant.
 |
    | Scheduling              | - Hours
- Days of the week
                                                                                                                           | Schedule the upgrade task for a specific time and days of the week.                                                                                                                                                                                                                                                                                                                                                                                                                                    |
14. Specify a **Download Source**, or multiple sources, from which Cortex XDR agent retrieves agent and content updates. The options provided help you to reduce external network bandwidth loads during updates. When all sources are selected, the download sources are prioritized in the following order: P2P &gt; Broker VM &gt; Cortex Cloud Server.

    To ensure your agents remain protected, the **Cortex Server** download source is always enabled to allow all Cortex XDR agents in your network to retrieve the content directly from the Cortex Cloud server on their following heartbeat.

    &gt; **Note:**
&gt; NoteLimitations in the content download process:
&gt; - When you install the Cortex XDR agent, the agent retrieves the latest content update version available. A freshly installed agent can take between five to ten minutes (depending on your network and content update settings) to retrieve the content for the first time. During this time, your endpoint is not protected.
&gt; - When you upgrade a Cortex XDR agent to a newer Cortex XDR agent version, if the new agent cannot use the content version running on the endpoint, the new content update will start within one minute in P2P, and within five minutes from Cortex XSIAM.

- Select all: Selected
- Clear
                                                                                                            | When selected, all download source options are enabled.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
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
If you have a Palo Alto Networks Broker VM in your network, you can leverage the Local Agent Settings applet to cache release upgrades and content updates. When the Broker VM is enabled and configured appropriately (refer to [Activate Local Agent Settings](../../../../cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-local-agent-settings.md)) , it retrieves the latest installers and content files every 15 minutes, downloading them only if they are not already stored locally. The Broker VM stores this content for 7 days and agent installers for up to 30 days from the agent's last request.
If the files are not available on the Broker VM at the time of the request, the agent proceeds to download the files directly from the Cortex Cloud server.
When you select multiple Broker VMs, the agent chooses a Broker VM randomly for each download request.
 |
15. Configure **Network Location Configuration** for your Cortex XDR agents. If you configure host firewall rules in your network, you must:

    * Enable **Network Location Configuration Action Mode**, so that Cortex Cloud can test the network location of your device.
    * Configure your network's DNS name and its internal IP address.

    If the Cortex XDR agent detects a network change on the endpoint, the agent triggers the device location test and re-calculates the policy according to the new location.

- Action Mode: Enabled
- Disabled
 | When **Enabled**, a domain controller (DC) test checks whether the device is connected to the internal network or not. If the device is connected to the internal network, it is determined to be in the organization. If the DC test fails or returns an external domain, Cortex Cloud performs a DNS connectivity test.                        |
    | DNS Name    | Your network's DNS name                    | The Cortex XDR agent tests network location by submitting a Domain Name Server (DNS) name that is known only to the internal network. If the DNS returns the pre-configured internal IP address, the device is determined to be within the organization. If the DNS IP address cannot be resolved, the device is deemed to be located elsewhere. |
    | IP Address  | Your network's DNS internal IP address     | Enter the internal DNS IP address to be used by the DNS test.                                                                                                                                                                                                                                                                                    |
16. Define **Agent Proxy Settings**.

    Select whether to **Enable** or **Disable** **Direct Server Access** for the agent when connected using a proxy.
17. Configure **Agent Certificates**. For improved security, enforce the use of root CA that is provided by Palo Alto Networks rather than on the local machine.

- Certificate Enforcement: Enabled
- Disabled
- Disabled (Notify)
 | When enabled, certificate enforcement is enabled.
&gt; **Note:**
&gt; If the Cortex XDR agent is initially unable to communicate without the local store, enforcement is not enabled and the agent will show as partially protected.
When set to **Disabled (Notify)**, Cortex XDR agents with this policy will trigger a banner in the server to notify customers about potential risk, and will direct them to change the certificate and the setting. The **Last Certificate Enforcement Fallback** column of the **All Endpoints** table is updated, and management audit logs related to the local store fallback are received by the server.
When set to **Disabled**, Cortex XDR agents with this policy will trigger a banner in the server to notify customers about potential risk, and will direct them to change the certificate and the setting. The **Last Certificate Enforcement Fallback** column of the **All Endpoints** table is not updated, and no management audit logs related to the local store fallback are received by the server.
 |
18. Configure **IT Metrics**, to define setting for collecting IT metrics on the endpoint.

- Collect IT Data: Enabled
- Disabled
 | When enabled, the Cortex XDR agent collects IT data that provides visibility into IT performance on the agent. |
19. Configure **Data Generation Providers**, to define data generation provider types from which endpoints collect data. By default, all data generation provider types are enabled. We do not recommend disabling data generation providers unless really necessary, because it has an impact on the security coverage of your endpoints. Consult with Customer Support before you disable any of these options.

- Disable Specific Data Generation Providers: Data Generation Module
- Event Log Provider
- System Call Provider
- Remote Procedure Call Provider
- .NET Provider
- Device Driver IO Control Provider
 | To disable data collection from specific data generation provider types, select one or more options. If you select **Data Generation Module**, all provider types are disabled. |
20. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

**macOS**

1. Add a new profile and define basic settings.
   1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

