# Set up agent settings profiles

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-xdr
Summary: Configure agent settings profiles for Cortex XDR endpoints.
Use agent settings profiles to customize Cortex XDR agent settings for different platforms and groups of users.

The tasks below are organized according to the operating systems used by your organization's endpoints, and describe the settings on the **Standard** tab. Windows, macOS, and Linux profiles also have a **Targeted** tab, and Linux profiles have a **Cloud Optimized** tab, for agents installed with those agent types. See [Settings by agent type](#settings-by-agent-type).

**Windows**

To see which of these settings are available on the **Targeted** tab, see [Settings by agent type](#settings-by-agent-type).

1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

    &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

    1. Select the **Windows** platform, and **Agent Settings** as the profile type.
    2. Click **Next**.
    3. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
    4. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2. For **Disk Space**, configure the amount of disk space to allot for Cortex XDR agent logs. Specify a value in MB from 100 to 10,000 (default is 5,000).
3.  Configure the **User Interface** options for Cortex XDR.

    By default, Cortex XDR uses the settings specified in the default agent settings profile and displays the default configuration in parentheses. When you select a setting other than the default, you override the default configuration for the profile.

    - Tray Icon: Visible (default)
- Tray Icon: Hidden
- XDR Agent Console Access: Enabled
- XDR Agent Console Access: Disabled
- XDR Agent User Notifications: Enabled
- XDR Agent User Notifications: Disabled

4.  Customize **Agent Security** settings. By default, the Cortex XDR agent protects all agent components. However, you can configure protection with more granularity for Cortex XDR agent services, processes, files, registry values and tampering protection.

    &gt; **Note:**
&gt; NoteIn Traps 5.0.6 and later releases, when protection is enabled, access will be read-only. In earlier Traps releases, enabling protection disables all access to services, processes, files, and registry values.

    1.  Enable **XDR Agent Tampering Protection**.

        &gt; **Note:**
&gt; NoteIf you choose the **Enable** option, you must also enable **XDR Agent Tampering Protection** in the malware profile and set it to **Block**. Ensure that both profiles are assigned to the same endpoints.

    2. You can customize the following options:

    - Service Protection: Enabled
- Service Protection: Disabled
- Process Protection: Enabled
- Process Protection: Disabled
- Pipe Protection: Enabled
- Pipe Protection: Disabled
- File Protection: Enabled
- File Protection: Disabled
- Registry Protection: Enabled
- Registry Protection: Disabled

5.  For **Uninstall Password**, configure an uninstall password.

    Define and confirm an encrypted password that the user must specify to uninstall the Cortex XDR agent. The uninstall password, also known as the supervisor password, is also used to protect against tampering attempts using Cytool commands. The password must contain:

    * 15 to 32 characters
    * At least one of each of the following:
      * Lower-case letter
      * Upper-case letter
      * Number
      * Special character: \`_!@#%_
6.  Configure **Windows Security Center Integration**.

    The Windows Security Center is a reporting tool that monitors the system health and security state of Windows endpoints on Windows 7 and later releases.

    &gt; **Note:**
&gt; NoteWhen you enable Cortex XDR agent registration with the Windows Security Center, Windows automatically shuts down Microsoft Defender on Windows-based workstation endpoints. If you still want to allow Microsoft Defender to run on a workstation endpoint where Cortex XDR is installed, you must use the **Disable** option. However, Palo Alto Networks does not recommend running Windows Defender and the Cortex XDR agent on the same endpoint, because this may cause performance and incompatibility issues with Global Protect and other applications.
&gt; On Windows-based servers, ensure that Windows Defender is disabled. This can be done using a Group Policy Object (GPO) or another group management tool of your choice.

    - Windows Security Integration: Enabled
- Windows Security Integration: Enabled No Patches
- Windows Security Integration: Disabled
- Report Agent Out of Date Status to Windows Security Center: Enabled
- Report Agent Out of Date Status to Windows Security Center: Disabled

7.  Configure **Issues Data** collection options.

    When the Cortex XDR agent generates issues for process-related activity on the endpoint, the agent collects the contents of memory and other data about the event, in what is known as an issue data dump file. You can configure the Cortex XDR agent to automatically upload issue data dump files to Cortex XDR.

    - Issue Data Dump File Size: Small
- Issue Data Dump File Size: Medium
- Issue Data Dump File Size: Full
- Automatically Upload Issue Data Dump File: Enabled
- Automatically Upload Issue Data Dump File: Disabled

8.  Enable **XDR Pro Endpoint Capabilities**, and then configure the capabilities required by your organization. The Cortex XDR Pro features are hidden until you enable this option.

    &gt; **Note:**
&gt; NoticeRequires a Cortex XDR Pro per Endpoint license. When you enable this feature, a Cortex XDR Pro per Endpoint license is consumed.

    - Monitor and Collect Enhanced Endpoint Data: Enabled
- Monitor and Collect Enhanced Endpoint Data: Disabled
- Enable Host Insights Capabilities: Enabled
- Enable Host Insights Capabilities: Disabled
- Endpoint Information Collection: Enabled
- Endpoint Information Collection: Disabled
- File Search and Destroy Action Mode: Enabled
- File Search and Destroy Action Mode: Disabled
- Monitor and Collect Forensics Data: Enabled
- Monitor and Collect Forensics Data: Disabled
- Distributed Network Scan: Enabled
- Distributed Network Scan: Disabled

9.  Configure **XDR Cloud** for hosts running on cloud platforms. By default (auto-detect mode), the agent detects whether an endpoint is a cloud-based (container) installation or a permanent installation, and uses license allocation accordingly.

    - XDR Cloud: Auto-detect
- XDR Cloud: Enabled

10. Configure **Response Actions** for specific applications or processes, using an Allow list.

    If you need to isolate an endpoint, but want to allow access for a specific application or process, add it to the **Network Isolation Allow List**. Keep the following considerations in mind:

    * When you add a specific application to your allow list from network isolation, the Cortex XDR agent continues to block some internal system processes. This is because some applications, for example, ping.exe, can use other processes to facilitate network communication. As a result, if the Cortex XDR agent continues to block an application you included in your allow list, you may need to perform additional network monitoring to determine the process that facilitates the communication, and then add that process to the allow list.
    * For VDI sessions, use of the network isolation response action can disrupt communication with the VDI host management system, thereby stopping access to the VDI session. Therefore, before using the response action, you must add the VDI processes and corresponding IP addresses to your allow list.

    1. Click **Add** to add an entry to the allow list.
    2. Specify the Process Path that you want to allow, and the IPv4 or IPv6 address of the endpoint. Use the **`*`** wildcard on either side to match any process or IP address. For example, specify **`*`** as the process path and an IP address to allow any process to run on the isolated endpoint with that IP address. Conversely, specify **`*`** as the IP address and a specific process path to allow the process to run on any isolated endpoint that receives this profile.
    3. Click the check mark.
11. Configure **Backup Management** to backup endpoint data.

    - Shadowcopy Activation: Enabled
- Shadowcopy Activation: Disabled
- Disk Space Limitation: Disk space in MB — Limits the amount of disk space in MB that can be used for endpoint data backup.

12. Configure the **Content Configuration**, select the method used to update content on your endpoints.

    &gt; **Warning:**
&gt; WarningIf you disable or delay automatic-content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; Note- If you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex XDR, and then disables content updates on the endpoint.
&gt; - When you add a Cortex XDR agent to an endpoint group with a disabled content auto-upgrades policy, the policy is applied to the added agent as well.

    - Content Auto-update: Enabled
- Content Auto-update: Disabled (default)
- Content Staging: Enabled
- Content Staging: Disabled (default)
- Content Rollout: Immediately
- Content Rollout: Delayed

13. Agent Auto-Upgrade is disabled by default. Before enabling Auto-Update for Cortex XDR agents, make sure to consult with all relevant stakeholders in your organization.

    &gt; **Note:**
&gt; NoteAutomatic upgrades are not supported with non-persistent VDI and temporary sessions.

    - Agent Auto-Upgrade: Enabled
- Agent Auto-Upgrade: Disabled (Default)
- Automatic Upgrade Scope: Latest agent release
- Automatic Upgrade Scope: One release before the latest one
- Automatic Upgrade Scope: Only maintenance releases
- Automatic Upgrade Scope: Only maintenance releases in a specific version
- Upgrade Rollout: Immediate
- Upgrade Rollout: Delayed
- Scheduling: Hours
- Scheduling: Days of the week

14. Specify a **Download Source**, or multiple sources, from which Cortex XDR agent retrieves agent and content updates. The options provided help you to reduce external network bandwidth loads during updates. When all sources are selected, the download sources are prioritized in the following order: P2P &gt; Broker VM &gt; Cortex XDR Server.

    To ensure your agents remain protected, the **Cortex Server** download source is always enabled to allow all Cortex XDR agents in your network to retrieve the content directly from the Cortex XDR server on their following heartbeat.

    &gt; **Note:**
&gt; NoteLimitations in the content download process:
&gt; - When you install the Cortex XDR agent, the agent retrieves the latest content update version available. A freshly installed agent can take between five to ten minutes (depending on your network and content update settings) to retrieve the content for the first time. During this time, your endpoint is not protected.
&gt; - When you upgrade a Cortex XDR agent to a newer Cortex XDR agent version, if the new agent cannot use the content version running on the endpoint, the new content update will start within one minute in P2P, and within five minutes from Cortex XDR.

    - Select all: Selected
- Select all: Clear
- P2P: 33221 (default port)
- P2P: custom port
- Broker VM: Select all
- Broker VM: Brokers
- Broker VM: Clusters

15. Configure **Network Location Configuration** for your Cortex XDR agents. If you configure host firewall rules in your network, you must:

    * Enable **Network Location Configuration Action Mode**, so that Cortex XDR can test the network location of your device.
    * Configure your network's DNS name and its internal IP address.

    If the Cortex XDR agent detects a network change on the endpoint, the agent triggers the device location test and re-calculates the policy according to the new location.

    - Action Mode: Enabled
- Action Mode: Disabled
- DNS Name: Your network's DNS name — The Cortex XDR agent tests network location by submitting a Domain Name Server (DNS) name that is known only to the internal network. If the DNS returns the pre-configured internal IP address, the device is determined to be within the organization. If the DNS IP address cannot be resolved, the device is deemed to be located elsewhere.
- IP Address: Your network's DNS internal IP address — Enter the internal DNS IP address to be used by the DNS test.

16. Define **Agent Proxy Settings**.

    Select whether to **Enable** or **Disable** **Direct Server Access** for the agent when connected using a proxy.
17. Configure **Agent Certificates**. For improved security, enforce the use of root CA that is provided by Palo Alto Networks rather than on the local machine.

    - Certificate Enforcement: Enabled
- Certificate Enforcement: Disabled
- Certificate Enforcement: Disabled (Notify)

18. Configure **IT Metrics**, to define setting for collecting IT metrics on the endpoint.

    - Collect IT Data: Enabled
- Collect IT Data: Disabled

19. Configure **Data Generation Providers**, to define data generation provider types from which endpoints collect data. By default, all data generation provider types are enabled. We do not recommend disabling data generation providers unless really necessary, because it has an impact on the security coverage of your endpoints. Consult with Customer Support before you disable any of these options.

    - Disable Specific Data Generation Providers: Data Generation Module
- Disable Specific Data Generation Providers: Event Log Provider
- Disable Specific Data Generation Providers: System Call Provider
- Disable Specific Data Generation Providers: Remote Procedure Call Provider
- Disable Specific Data Generation Providers: .NET Provider
- Disable Specific Data Generation Providers: Device Driver IO Control Provider

20. Configure **Agentic Endpoint Security (AES)** to secure the non-binary endpoint attack surface, including AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages such as npm and pip. The Cortex XDR agent discovers agentic software running on the endpoint and remediates risks based on your AES policy. To learn more, or for information about AES policies, discovered agentic software, and remediating findings, see [Agentic Endpoint Security with Koi](https://docs.koi.ai/).

    &gt; **Note:**
&gt; License TypeRequires the Agentic Endpoint Security (AES) license or the Cortex XDR ONE license. AES is supported on Cortex XDR, Cortex XSIAM, and Cortex AES tenants. Legacy tenants are not supported.

    - AES run-mode: Enabled
- AES run-mode: Disabled (default)
- AES run-mode: AES only (Deprecated)

    &gt; **Warning:**
&gt; Important**AES only** is deprecated and falls back to **Disabled** on Cortex XDR agent 9.4 and later. To run AES without the other Cortex XDR capabilities, install the agent with the **Targeted** agent type and configure AES run-mode on the **Targeted** tab of the profile.

21. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

**macOS**

To see which of these settings are available on the **Targeted** tab, see [Settings by agent type](#settings-by-agent-type).

1. Add a new profile and define basic settings.
   1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

   2. Select the **macOS** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name** for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2. For **Disk Space**, configure the amount of disk space to allot for Cortex XDR agent logs. Specify a value in MB from 100 to 10,000 (default is 5,000).
3.  Configure the **User Interface** options for Cortex XDR.

    By default, Cortex XDR uses the settings specified in the default agent settings profile and displays the default configuration in parentheses. When you select a setting other than the default, you override the default configuration for the profile.

- Tray Icon: Visible (default)
- Hidden
 | Choose whether you want the Cortex XDR agent icon to be **Visible** or **Hidden** in the notification area (system tray).
|
    | XDR Agent Console Access     | - Enabled
- Disabled
         | When enabled, allows access to Cortex XDR.
|
    | XDR Agent User Notifications | - Enabled
- Disabled
         | Enable this option to operate display notifications in the notifications area on the endpoint. When you enable notifications, you can use the default notification messages that are displayed for each option, or provide custom text for each notification type. You can also customize a notification footer. Options include:
- Device Control Violation Notifications &gt; **Note:** &gt; Disabling Device Control Violation notifications is only supported on endpoints running Cortex XDR agent version 8.6 and above.
- Live Terminal User Notifications: You can select to **Request end-user permission** to start the session. If the end user denies the request, you will not be able to initiate a Live Terminal session on the endpoint. You can select to **Request end-user permission** to start the session. If the end user denies the request, you will not be able to initiate a Live Terminal session on the endpoint.
- Live Terminal Active Session Indication: Enable this option to display a blinking light ([image: live-terminal-indication.png]) on the status bar for the duration of the remote session to indicate to the end user that a Live Terminal session is in progress.
- Persistent Isolation Notification
- Endpoint Network Isolation Notification
- Endpoint Network Un-Isolation Notification
- Blocked Connectivity Notification
- Exploit/Malware Events Set to Block
- Restriction Events Set to Block
- Restriction Events Set to Notify User
- Notification Footer Text
- USB Device Was Blocked
- USB Disk Drive Was Allowed in Read-Only Mode &gt; **Note:** &gt; You can enable the option to maintain a persistent notification regarding the disconnection of the endpoint from the network. The settings **Persistent Isolation Notification** and **Blocked Connectivity Notification** must be enabled. Until the threat on the endpoint has been removed, the endpoint remains disconnected from the network.
 |
4.  For **Agent Security**, configure **XDR Agent Tampering Protection** (default is **Enabled**). By default, the Cortex XDR agent protects all agent components.

    &gt; **Note:**
&gt; NoteIf you choose the **Enabled** option, you must also set **Anti Tampering Protection** in the malware security profile to **Block**, and ensure that both profiles are assigned to the same endpoints.


## Parts

- [Part 2](set-up-agent-settings-profiles--02-part-2.md)
- [Part 3](set-up-agent-settings-profiles--03-part-3.md)
- [Part 4](set-up-agent-settings-profiles--04-settings-by-agent-type.md)
