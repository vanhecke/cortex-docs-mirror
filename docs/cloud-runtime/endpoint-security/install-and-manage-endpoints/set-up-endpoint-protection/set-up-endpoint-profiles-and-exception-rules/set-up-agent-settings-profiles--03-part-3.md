# Set up agent settings profiles

Path: Cortex Cloud Runtime Security > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-cloud-runtime, cortex-cloud
Part: 3 of 5
   2. Select the **macOS** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name** for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2. For **Disk Quota**, configure the amount of disk space to allot for Cortex XDR agent logs. Specify a value in MB from 100 to 10,000 (default is 5,000).
3.  Configure the **User Interface** options for Cortex Cloud.

    By default, Cortex Cloud uses the settings specified in the default agent settings profile and displays the default configuration in parentheses. When you select a setting other than the default, you override the default configuration for the profile.

- Tray Icon: Visible (default)
- Hidden
 | Choose whether you want the Cortex XDR agent icon to be **Visible** or **Hidden** in the notification area (system tray).
|
    | XDR Agent Console Access     | - Enabled
- Disabled
         | When enabled, allows access to Cortex Cloud.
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

    &gt; **Note:**
&gt; NoteWhen protection is enabled, access to services, processes, files, and registry values will be read-only.

5.  For **Uninstall Password**, configure an uninstall password.

    Define and confirm an encrypted password that the user must specify to uninstall the Cortex XDR agent. The uninstall password, also known as the supervisor password, is also used to protect against tampering attempts via Cytool commands. The password must contain:

    * 15 to 32 characters
    * At least one of each of the following:
      * Lower-case letter
      * Upper-case letter
      * Number
      * Special character: _!@#%_
6.  Configure **Issues Data** collection options.

    When the Cortex XDR agent generates issues for process-related activity on the endpoint, the agent collects the contents of memory and other data about the event, in what is known as an issue data dump file. You can configure the Cortex XDR agent to automatically upload issue data dump files to Cortex Cloud.

- Issue Data Dump File Size: Small
- Medium
- Full
 | The **Full** option creates the largest and most complete set of information.                            |
    | Automatically Upload Issue Data Dump File | - Enabled
- Disabled
          | During event investigation, if automatic upload was disabled, you can still manually retrieve this data. |
7.  &gt; **Note:**
&gt; NoticeRequires a Cortex Cloud Pro per Endpoint license. When you enable this feature, a Cortex Cloud Pro per Endpoint license is consumed.

    Enable **XDR Pro Endpoint Capabilities**, and then configure the capabilities required by your organization. The Cortex Cloud Pro features are hidden until you enable this option.

- Monitor and Collect Enhanced Endpoint Data: Enabled
- Disabled
 | By default, the Cortex XDR agent collects information about events that occur on the endpoint. If you enable Behavioral Threat Protection in a Malware security profile, the Cortex XDR agent also collects information about all active file, process, network, and registry activity on an endpoint. When you enable the Cortex XDR agent to monitor and collect enhanced endpoint data, Cortex Cloud shares the detailed endpoint information with other Cortex apps. The information can help to provide the endpoint context when a security event occurs, so that you can gain insight into the overall event scope during an investigation. The event scope includes all activities that took place during an attack, the endpoints that were involved, and the damage caused. When disabled, the Cortex XDR agent will not share endpoint activity logs.                                                                                                                                                        |
    | Enable Host Insights Capabilities          | - Enabled
- Disabled
 | &gt; **Note:**
&gt; **Notice**
&gt; Requires Host Insights add-on.
When enabled, the various host insight capabilities can be configured.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
    | Endpoint Information Collection            | - Enabled
- Disabled
 | When enabled, the Cortex XDR agent collects Host Inventory information such as users, groups, services, drivers, hardware, and network shares, as well as information about applications installed on the endpoint, including CVE and installed KBs for Vulnerability Assessment.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
    | File Search and Destroy Action Mode        | - Enabled
- Disabled
 | When enabled, the Cortex XDR agent collects detailed information about files on the endpoint to create a files inventory database. The agent locally monitors any actions performed on these files and updates the local files inventory database in real-time.
With this option you can also select the **File Search and Destroy Monitored File Types** where Cortex Cloud monitors all the files on the endpoint, or only common file types. If you choose **Common** file types, Cortex Cloud monitors the following file types:
`acm, apk, ax, bat, bin, bundle, csv, dll, dmg, doc, docm, docx, dylib, efi, hta, jar, js, jse, jsf, lua, mpp, mppx, mui, o, ocx, pdf, pkg, pl, plx, pps, ppsm, ppsx, ppt, pptm, pptx, py, pyc, pyo, rb, rtf, scr, sh, vds, vsd, wsf, xls, xlsm, xlsx, xsdx,` and `zip`.
Additionally, you can exclude files that exist under a specific local path on the endpoint from inclusion in the files database.
 |
    | Monitor and Collect Forensics Data         | - Enabled
- Disabled
 | &gt; **Note:**
&gt; **Notice**
&gt; Requires Forensics Add-on.
When enabled, the Cortex XDR agent collects detailed information about what happened on your endpoint, to create a forensics database. Define the following to enable collection and collection time intervals for the following entity types:
- Process Execution
- File Access
- Persistence
- Command History
- Network
- Search Collections
Data collected by the agent is displayed on the tenant's **Forensics** page.
                                                                                                                                                                                                                                                                                                                                                             |
8.  Configure **XDR Cloud** for hosts running on cloud platforms. By default (auto-detect mode), the agent detects whether an endpoint is a cloud-based (container) installation or a permanent installation, and uses license allocation accordingly.

- XDR Cloud: Auto-detect
- Enabled
 | If you set this to **Enabled** in the profile, any agent using this profile will be treated as if it is a cloud-based agent for licensing purposes. |
9.  Configure **Response Actions** for specific applications or processes, using an Allow list.

    If you need to isolate an endpoint, but want to allow access for a specific application or process, add it to the **Network Isolation Allow List**. Keep the following considerations in mind:

    When you add a specific application to your allow list from network isolation, the Cortex XDR agent continues to block some internal system processes. This is because some applications, for example, ping.exe, can use other processes to facilitate network communication. As a result, if the Cortex XDR agent continues to block an application you included in your allow list, you may need to perform additional network monitoring to determine the process that facilitates the communication, and then add that process to the allow list.

    1. Click **Add** to add an entry to the allow list.
    2. Specify the Process Path that you want to allow, and the IPv4 or IPv6 address of the endpoint. Use the **`*`** wildcard on either side to match any process or IP address. For example, specify **`*`** as the process path and an IP address to allow any process to run on the isolated endpoint with that IP address. Conversely, specify **`*`** as the IP address and a specific process path to allow the process to run on any isolated endpoint that receives this profile.
    3. Click the check mark.
10. Configure **Backup Management**.

- Time Machine Activation: Enabled
- Disabled
 | When enabled, this option automatically turns on the **Time Machine** setting of the endpoint. This ensures that the data is backed up and may be recovered in cases of any security breaches or loss of data. |
11. Configure the method used to update content on your endpoints.

    &gt; **Warning:**
&gt; WarningIf you disable or delay automatic-content updates provided by Palo Alto Networks, it may affect the security level in your organization.

    &gt; **Note:**
&gt; NoteIf you disable content updates for a newly installed agent, the agent retrieves the content for the first time from Cortex Cloud, and then disables content updates on the endpoint.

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
12. Agent Auto-Upgrade is disabled by default. Before enabling Auto-Update for Cortex XDR agents, make sure to consult with all relevant stakeholders in your organization.

    &gt; **Note:**
&gt; NoteAutomatic upgrades are not supported with non-persistent VDI and temporary sessions.
&gt; When a Cortex XDR agent is added to an endpoint group, it inherits the group's policy, including the disabled content auto-upgrades setting.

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
    | Scheduling              | - Hours
- Days
- Weeks
                                                                                                                         | Schedule the upgrade task for a specific time and days of the week.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
13. Specify a **Download Source**, or multiple sources, from which Cortex XDR agent retrieves agent and content updates. The options provided help you to reduce external network bandwidth loads during updates. When all sources are selected, the download sources are prioritized in the following order: P2P &gt; Broker VM &gt; Cortex Cloud Server.

    To ensure your agents remain protected, the **Cortex Server** download source is always enabled to allow all Cortex XDR agents in your network to retrieve the content directly from the Cortex Cloud server on their following heartbeat.

    &gt; **Note:**
&gt; NoteLimitations in the content download process:
&gt; - When you install the Cortex XDR agent, the agent retrieves the latest content update version available. A freshly installed agent can take between five to ten minutes (depending on your network and content update settings) to retrieve the content for the first time. During this time, your endpoint is not protected.
&gt; - When you upgrade a Cortex XDR agent to a newer Cortex XDR agent version, if the new agent cannot use the content version running on the endpoint, the new content update will start within one minute in P2P, and within five minutes from Cortex XSIAM.

