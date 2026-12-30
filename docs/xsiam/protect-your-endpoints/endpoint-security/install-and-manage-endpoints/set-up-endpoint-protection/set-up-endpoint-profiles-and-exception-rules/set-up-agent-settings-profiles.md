# Set up agent settings profiles

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-xsiam
Summary: Configure Cortex XDR agent settings profiles for endpoint communication, upgrades, and protection behavior in Cortex XSIAM.
Use agent settings profiles to customize Cortex XDR agent settings for different platforms and groups of users.

The tasks below are organized according to the operating systems used by your organization's endpoints, and describe the settings on the **Standard** tab. Linux profiles have a **Cloud Optimized** tab for agents installed with the Cloud Optimized agent type. See [Settings by agent type](#settings-by-agent-type).

**Windows**

1. Add a new profile and define basic settings.
   1.  Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       &gt; **Note:**
&gt; NoteNew profiles based on imported profiles are added, and do not replace existing ones.

   2. Select the **Windows** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2. For **Disk Quota**, configure the amount of disk space to allot for Cortex XDR agent logs. Specify a value in MB from 100 to 10,000 (default is 5,000).
3.  Configure the **User Interface** options for Cortex XSIAM.

    By default, Cortex XSIAM uses the settings specified in the default agent settings profile and displays the default configuration in parentheses. When you select a setting other than the default, you override the default configuration for the profile.

- Tray Icon: Visible (default)
- Hidden
 | Choose whether you want the Cortex XDR agent icon to be **Visible** or **Hidden** in the notification area (system tray).
|
    | XDR Agent Console Access     | - Enabled
- Disabled
         | When enabled, allows access to Cortex XSIAM.
|
    | XDR Agent User Notifications | - Enabled
- Disabled
         | Enable this option to operate display notifications in the notifications area on the endpoint. When you enable notifications, you can use the default notification messages that are displayed for each option, or provide custom text for each notification type. You can also customize a notification footer. Options include:
- Device Control Violation Notifications &gt; **Note:** &gt; Disabling Device Control Violation notifications is only supported on endpoints running Cortex XDR agent version 8.6 and above.
- Live Terminal User Notifications: You can select to **Request end-user permission** to start the session. If the end user denies the request, you will not be able to initiate a Live Terminal session on the endpoint.
- Live Terminal Active Session Indication: Enable this option to display a blinking light ([image: live-terminal-indication.png]) on the tray icon for the duration of the remote session to indicate to the end user that a Live Terminal session is in progress.
- Persistent Isolation Notification
- Endpoint Network Isolation Notification
- Endpoint Network Un-Isolation Notification
- Blocked Connectivity Notification
- Exploit/Malware Events Set to Block
- Restriction Events Set to Block
- Restriction Events Set to Notify User
- Notification Footer Text
- USB Device Was Blocked
- USB Disk Drive Was Allowed in Read-Only Mode
&gt; **Note:**
&gt; You can enable the option to maintain a persistent notification regarding the disconnection of the endpoint from the network. The settings **Persistent Isolation Notification** and **Blocked Connectivity Notification** must be enabled. Until the threat on the endpoint has been removed, the endpoint remains disconnected from the network.
 |
4.  Customize **Agent Security** settings. By default, the Cortex XDR agent protects all agent components. However, you can configure protection with more granularity for Cortex XDR agent services, processes, files, registry values, and tampering protection.

    &gt; **Note:**
&gt; NoteIn Traps 5.0.6 and later releases, when protection is enabled, access will be read-only. In earlier Traps releases, enabling protection disables all access to services, processes, files, and registry values.

    1.  Enable **XDR Agent Tampering Protection**.

        &gt; **Note:**
&gt; NoteIf you choose the **Enable** option, you must also enable **XDR Agent Tampering Protection** in the malware profile and set it to **Block**. Ensure that both profiles are assigned to the same endpoints.

    2. You can customize the following options:

- Service Protection: Enabled
- Disabled
 | Protects against stopping agent services. When this protection is enabled, agent services won't accept operating system stop requests.                                         |
    | Process Protection  | - Enabled
- Disabled
 | Protects against attempts to tamper with agent processes; injecting into them, terminating them, reading, or writing into their virtual memory.                                |
    | File Protection     | - Enabled
- Disabled
 | Protects against attempts to tamper with agent files; deleting, replacing, renaming, moving, or writing files/directories.                                                     |
    | Registry Protection | - Enabled
- Disabled
 | Protects against attempts to tamper with agent registry settings and agent policies, such as deleting, adding, and renaming registry keys or values which belong to the agent. |
    | Pipe Protection     | - Enabled
- Disabled
 | Protects against attempts to tamper with the agent's pipe-based inter-process communication (IPC) mechanism.                                                                   |
5.  For **Uninstall Password**, configure an uninstall password.

    Define and confirm an encrypted password that the user must specify to uninstall the Cortex XDR agent. The uninstall password, also known as the supervisor password, is also used to protect against tampering attempts using Cytool commands. The password must contain:

    * 15 to 32 characters
    * At least one of each of the following:
      * Lower-case letter
      * Upper-case letter
      * Number
      * Special character: _!@#%_
6.  Configure **Windows Security Center Integration**.

    The Windows Security Center is a reporting tool that monitors the system health and security state of Windows endpoints on Windows 7 and later releases.

    &gt; **Note:**
&gt; NoteWhen you enable Cortex XDR agent registration with the Windows Security Center, Windows automatically shuts down Microsoft Defender on Windows-based workstation endpoints. If you still want to allow Microsoft Defender to run on a workstation endpoint where Cortex XSIAM is installed, you must use the **Disable** option. However, Palo Alto Networks does not recommend running Windows Defender and the Cortex XDR agent on the same endpoint, because this might cause performance and incompatibility issues with Global Protect and other applications.
&gt; On Windows-based servers, ensure that Windows Defender is disabled. This can be done using a Group Policy Object (GPO) or another group management tool of your choice.

| Item | Options | More details |
| --- | --- | --- |
| Windows security Integration | Enabled | The Cortex XDR agent registers with the Windows Security Center as an official Antivirus (AV) software product. As a result, Windows automatically shuts down Microsoft Defender on the endpoint, except for endpoints that are running Windows Server versions. |
To avoid performance issues, Palo Alto Networks recommends that you disable or remove Windows Defender from Windows Server-based endpoints where the Cortex XDR agent is installed.
 |
    | Windows security integration                               | Enabled No patches                         | (Traps 5.0 release only) Select this option if you want to register the agent with the Windows Security Center, but prevent Windows from automatically installing Meltdown/Spectra vulnerability patches on the endpoint.                                                                                                                                                                                                                                         |
    | Windows security integration                               | Disabled                                   | The Cortex XDR agent does not register with the Windows Action Center. As a result, Windows Action Center might indicate that virus protection is off, depending on other security products that are installed on the endpoint.                                                                                                                                                                                                                                   |
    | Report Agent Out of Date Status to Windows Security Center | - Enabled
- Disabled
 | When enabled, the Cortex XDR agent will report every time that the connection to the server is lost for more than seven days. Each time that the agent reconnects, the count restarts.
This setting is available when **Windows Security Integration** is set to either **Enabled** or **Enabled No Patches**.
                                                                                                |
7.  Configure **Issues Data** collection options.

    When the Cortex XDR agent generates issues for process-related activity on the endpoint, the agent collects the contents of memory and other data about the event, in what is known as an issue data dump file. You can configure the Cortex XDR agent to automatically upload issue data dump files to Cortex XSIAM.

- Issue Data Dump File Size: Small
- Medium
- Full
 | The **Full** option creates the largest and most complete set of information.                            |
    | Automatically Upload Issue Data Dump File | - Enabled
- Disabled
          | During event investigation, if automatic upload was disabled, you can still manually retrieve this data. |
8.  Enable **XDR Pro Endpoint Capabilities**, and then configure the capabilities required by your organization. The Cortex XDR Pro features are hidden until you enable this option.

    &gt; **Note:**
&gt; NoticeRequires a Cortex XDR Pro per Endpoint license. When you enable this feature, a Cortex XDR Pro per Endpoint license is consumed.

- Monitor and Collect Enhanced Endpoint Data: Enabled
- Disabled
                                                                                                                                                                                                                                                                                                 | By default, the Cortex XDR agent collects information about events that occur on the endpoint. If you enable Behavioral Threat Protection in a Malware security profile, the Cortex XDR agent also collects information about all active file, process, network, and registry activity on an endpoint. When you enable the Cortex XDR agent to monitor and collect enhanced endpoint data, Cortex XSIAM shares the detailed endpoint information with other Cortex apps. The information can help to provide the endpoint context when a security event occurs, so that you can gain insight into the overall event scope during an investigation. The event scope includes all activities that took place during an attack, the endpoints that were involved, and the damage caused. When disabled, the Cortex XDR agent will not share endpoint activity logs.
|
    | Enable Host Insights Capabilities          | - Enabled
- Disabled
                                                                                                                                                                                                                                                                                                 | &gt; **Note:**
&gt; **Notice**
&gt; Requires Host Insights add-on.
When enabled, the various host insight capabilities can be configured.

|
    | Endpoint Information Collection            | - Enabled
- Disabled
                                                                                                                                                                                                                                                                                                 | When enabled, the Cortex XDR agent collects host inventory information such as users, groups, services, drivers, hardware, and network shares, as well as information about applications installed on the endpoint, including CVE and installed KBs for Vulnerability Assessment.
|
    | File Search and Destroy Action Mode        | - Enabled
- Disabled
                                                                                                                                                                                                                                                                                                 | When enabled, the Cortex XDR agent collects detailed information about files on the endpoint to create a files inventory database. The agent locally monitors any actions performed on these files and updates the local files inventory database in real-time.
With this option you can also select the **File Search and Destroy Monitored File Types** where Cortex XSIAM monitors all the files on the endpoint, or only common file types. If you choose **Common** file types, Cortex XSIAM monitors the following file types:
`bin, msi, doc, docx, docm, rtf, xls, xlsx, xlsm, pdf, ppt, pptx, pptm, ppsm, pps, ppsx, mpp, mppx, vsd, xsdx` and `wsf`.
A hash will also be computed for these file types: `zip, pe,` and `ole`.
File size is limited to 30 MB by default. Searches of files larger than 30 MB by hash are not supported.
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
- Remote Access
- Search Collections
Data collected by the agent is displayed on the tenant's **Forensics** page.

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
Depending on the type of scan you defined, the agent Ping scan takes 30 minutes, and Nmap takes 60 minutes. Following each scan, Cortex XDR aggregates the IP addresses that were collected, and displays the results in the **Asset Management** table.
 |
9.  Configure **XDR Cloud** for hosts running on cloud platforms. By default (auto-detect mode), the agent detects whether an endpoint is a cloud-based (container) installation or a permanent installation, and uses license allocation accordingly.


## Parts

- [Part 2](set-up-agent-settings-profiles--02-part-2.md)
- [Part 3](set-up-agent-settings-profiles--03-part-3.md)
- [Part 4](set-up-agent-settings-profiles--04-part-4.md)
- [Part 5](set-up-agent-settings-profiles--05-part-5.md)
- [Part 6](set-up-agent-settings-profiles--06-settings-by-agent-type.md)
