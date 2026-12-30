# Configure collection

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Forensics > Forensic investigations > Data collection > Configure collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/forensics/forensic-investigations/data-collection/configure-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/forensics/forensic-investigations/data-collection/configure-collection
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Configure forensic data collection settings.

On the configuration page, select the relevant categories and artifacts for collection.

**Configuration for collection**

> **Note:** ### Note
>
> **Note:** When search fields are specified, the search is limited based on those filters. If more than one entry is in a search filter field, the search returns entries that match any of them. For example: A **File Search** with two specified paths ("C:\Test\\" and "C:\Windows\\") will return results from both the Test and Windows folders.
>
> **Note:** If you specify multiple search fields, the search returns entries that match all the selected criteria. For example: A **File Search** with one path ("C:\Test") and one size filter (">= 100MB") will return results from the Test folder that are greater than or equal to 100 megabytes.
>
> **Note:** Not all artifacts within an artifact category support the same search fields. If an artifact does not support one of the specified fields, then that filter is not applied to the search results. For example, in Windows, a **Process Execution** search with the search field User Name="jsmith" will filter the CidSizeMRU, LastVisitedPidlMRU, and UserAssist artifacts for that user name. That user name will not filter results from the Amcache, Prefetch, and Shimcache artifacts because those artifacts do not have a User Name field.

You can create a search query by adding any of the following artifacts available for both triage and hunt collections:

- Archive History (Windows only): (Windows) 7-Zip Folder History: A registry key containing a list of archive files accessed using 7-Zip.
- Archive History (Windows only): (Windows) WinRAR ArcHistory: A registry key containing a list of archive files accessed using WinRAR.
- Browser History: (Windows, macOS) Chrome
- Browser History: (Windows, macOS) Chromium-Based
- Browser History: (Windows, macOS) Firefox
- Browser History: (Windows) Edge-Anaheim
- Browser History: (Windows) Edge-Spartan
- Browser History: (Windows) Internet Explorer
- Browser History: (macOS) Quarantine
- Browser History: (macOS) Safari
- Command History: (Windows) PSReadline: A record of commands typed into a PowerShell terminal by the user. The history file is enabled by default, starting with PowerShell 5 on Windows 10 or newer.
- Command History: (macOS) Shell History: Commands recorded to the history files for Bash and Zsh shells.
- Deleted Files (Windows only): (Windows) Recycle Bin: A Folder used by Windows as temporary storage for deleted files before permanent deletion.
- File Access: (Windows) Jumplists: A feature of the Windows Taskbar that provides shortcuts to users for recently accessed files or applications.
- File Access: (Windows) OpenSavePidlMRU: A registry key containing a list of recently opened and saved files for a user’s account.
- File Access: (Windows) Recent Files: Contents of the shortcut (.lnk) files found in a user's Recent folder. These files represent files recently accessed for a user account.
- File Access: (Windows) ShellBags: Registry keys that record user layout preferences for each folder with which the user interacts.
- File Access: (Windows) TypedPaths: A registry key containing a list of paths that the user typed into the Windows Explorer path bar.
- File Access: (macOS) Recent Documents: Plist files located within a user's Library directory that contain a list of documents accessed by that user.
- File Search: (Windows, macOS) File Search: Search for a file across endpoints by specifying a file path that can include wildcards, and then filter those results based on the file size, the file name (supports regular expressions), or file hash (MD5, SHA1, or SHA256).
- Log Search: (Windows) Event Log: A component of Microsoft Windows, where the user can view a record of events that occurred within a system or process.
- Log Search: (macOS) Apple Unified Logs: Predicate is a custom filter component for Apple Unified Logs.
- Network Data: (Windows) ARP Cache: A cache of Address Resolution Protocol (ARP) records for resolved MAC and IP addresses.
- Network Data: (Windows) DNS Cache: A cache of Domain Name System (DNS) records for resolved domains and IP addresses.
- Network Data: (Windows, macOS) Hosts File: Listing of entries from the etc/hosts file.
- Network Data: (macOS) Recent Places: A plist file located within a user's Library directory that contains a list of recently accessed servers and hosts.
- Persistence: (Windows) Drivers: Windows device drivers installed on each endpoint.
- Persistence: (Windows) Registry Persistence: A collection of registry keys that can be used for malware persistence.
- Persistence: (Windows) Scheduled Tasks: Tasks used to execute Windows programs or scripts at specified intervals.
- Persistence: (Windows) Services: Windows applications that run in the background and do not require user interaction.
- Persistence: (Windows) Shim Databases: Databases used by the Application Compatibility Infrastructure to apply shims to executables for backwards compatibility. These databases can be used to inject malicious code into legitimate processes and maintain persistence on an endpoint.
- Persistence: (Windows) Startup Folder: Contents of the shortcut .lnk files found in the Startup folder for both the system and users. The folders are used to launch applications during system startup or user logon.
- Persistence: (Windows) WMI Persistence: List of WMI EventConsumers and any EventFilters that are bound to them using a FilterToConsumerBinding. WMI EventConsumers can be used for fileless malware persistence.
- Persistence: (macOS) Cron: A system utility that executes programs or scripts at specified intervals.
- Persistence: (macOS) Launchd: Listing of applications and daemons configured to launch using the launchd process.
- Persistence: (macOS) Login Items: Plist files that contain applications, files, or folders configured to launch during user login.
- Process Execution: (Windows) Amcache: A registry hive used by the Application Compatibility Infrastructure to cache the details of executed or installed programs.
- Process Execution: (Windows) Background Activity Monitor: Per-user registry keys created by Background Activity Monitor (BAM) service to store the full paths of executable files and a timestamp, indicating when they were last executed.
- Process Execution: (Windows) CidSizeMRU: A registry key containing a list of recently launched applications.
- Process Execution: (Windows) LastVisitedPidlMRU: A registry key containing a list of the applications and folder paths associated with recently opened files found in the user’s OpenSavePidMRU key.
- Process Execution: (Windows) Prefetch: A type of file created to optimize application startup in Windows. These files contain a run count for each application, between one and eight timestamps of the most recent executions, and a record of all the files opened for a set duration after the application was started.
- Process Execution: (Windows) Recentfilecache: A cache created by the Application Compatibility Infrastructure to store the details of executed or installed programs (Windows 7 only).
- Process Execution: (Windows) Shimcache: A registry key used by the Application Compatibility Infrastructure to cache details about local executables.
- Process Execution: (Windows) UserAssist: A registry value that records a count for each application that a user launches via the Windows UI.
- Process Execution: (Windows) Windows Activities: A database containing user activity for a particular Microsoft user account, potentially across multiple devices. This is also called the Windows Timeline.
- Process Execution: (macOS) CoreAnalytics: A diagnostic log that contains details of files executed on the system.
- Process Execution: (macOS) Recent Applications: A plist file located within a user's Library directory that contains a list of applications opened by that user.
- Registry Search (Windows only): (Windows) Registry Search: Registry listings collected during Forensic investigation.
- Remote Access (Windows only): (Windows) AnyDesk Connection Logs: Records of activity found in the AnyDesk connection logs.
- Remote Access (Windows only): (Windows) AnyDesk Trace Logs: Records of activity found in the AnyDesk trace logs.
- Remote Access (Windows only): (Windows) LogMein: Records of activity found in the LogMeIn event logs.
- Remote Access (Windows only): (Windows) TeamViewer: Records of incoming TeamViewer connections found in the Connections_incoming.txt file.
- Remote Access (Windows only): (Windows) User Access Logging: A Windows Server feature that records details about client access to the server. Only found on Windows Server 2012 and newer.
- System Statistics (Windows only): (Windows) Application Resource Usage: A table in the System Resource Usage database that stores statistics pertaining to resource usage by running applications.
- System Statistics (Windows only): (Windows) Network Connectivity Usage: A table in the System Resource Usage database that stores statistics pertaining to network connections, containing the start time and duration of the connections for each network interface.
- System Statistics (Windows only): (Windows) Network Data Usage: A table in the System Resource Usage database that stores statistics pertaining to network data usage for running applications. Includes application path, network interface, bytes sent, and bytes received.
- User Searches: (Windows) WordWheelQuery: Registry key containing a list of terms that a user searched for in Windows Explorer.
- User Searches: (macOS) Spotlights Shortcuts: A plist file that contains the Spotlight search terms entered by each user and the items that they selected from the search results.

## Linux Artifacts Table

| Category | Schedule | Artifact & Description | Parameters / Options |
| --- | --- | --- | --- |
| **Core Linux** | 60 minutes | **Authorized Keys:** Contains public keys that are permitted to log in as a specific user via SSH. Attackers can add their own keys to this file to gain persistent access to a system. | **Comment:** regular expression (case-sensitive)Example: `tancref.*` |
|  |  |  |  |
|  |  | **Known Hosts:** The `known_hosts` file stores the public keys of SSH servers that a user has connected to. This helps to verify the server's identity and prevent man-in-the-middle attacks by alerting the user if the server's key changes. | **Host:** IP or hostname (regular expression)Example: `41.21.21.`*,* `.google.com` |
|  |  |  |  |
|  |  | **System Information:** Provides fundamental hardware and system information, including manufacturer, model, UUID, and memory details. This helps identify and profile the system. | **File Name:** regular expression (case-sensitive)Example: `[0-9A-F]{8}` |
|  |  |  |  |
|  |  | **Systemd Journal:** | None required |
|  |  | **Running Processes:** A detailed snapshot of running processes on the system. This includes process identifiers, user context, executable path, parent-child relationships, state, and performance metrics. It is a cornerstone artifact for live system analysis. | • **File Name:** regular expression (case-sensitive)Example: `[0-9A-F]{8}`• **Process Owner:** Entries are either numeric UIDs or text usernames.Example: `1001`• **Path:** file pathExample: `/usr/local/share/`*/bin/* |
|  |  |  |  |
|  |  | **Network Connections:** Lists active network connections and listening ports. Essential for identifying unauthorized network communications, malware command and control (C2) channels, or unexpected listening services. | • **Local IP:** IPv4 or IPv6 addressesExample: `10.0.0.5`• **Local Port**• **Local IP**• **Remote IP**• **Remote Port**• **Netstat Command Line**• **Netstat Process Name**• **Netstat Process Path** |
|  |  |  |  |
|  |  | **Firewall Rules:** Firewall rules (for example, from iptables) that control network traffic. Analyzing these rules is important for understanding the network security posture and identifying potentially malicious or overly permissive configurations.*NOTE: Supported only for the UFW tool (Firewall management tool for some Linux distributions such as Ubuntu)* |  |
| • **Source:** regular expression (case-insensitive)Example: `[0-9A-F]{8}.exe`• **Destination:** regular expression (case-insensitive)Example: `[0-9A-F]{8}.exe` |  |  |  |
|  |  |  |  |
|  |  | **Kernel Modules:** Lists kernel modules on the system, their state, and the associated file path. Malicious actors may use custom kernel modules (rootkits) to hide their presence or gain privileged access. | • **Module Name:** regular expression (case-insensitive)• **Module Path:** path |
|  |  |  |  |
|  |  | **Environment Variables:** Lists environment variables for a given context (for example, a user's shell or a specific process). These variables define the execution environment and can contain important paths, configurations, or sensitive data. | • **Key:** regular expression (case-sensitive)• **Value:** regular expression (case-sensitive) |
|  |  |  |  |
|  |  | **Mounted Filesystems:** Lists all mounted file systems, their sources (devices), types, and unique identifiers. This is useful for discovering connected storage, network shares, and understanding the file system layout. | None required |
|  |  | **User Login & Session History:** Records of user login sessions from the last command, showing who logged in, from where, and for how long. This is essential for auditing user access and investigating unauthorized logins. | User Login |
|  |  | **Command History:** Detailed records of commands from user shell history files (for example, `.bash_history`, `.zsh_history`). This artifact is essential for tracking user activity and command execution. | • **Command:**• **Executed by:** Entries are either numeric UIDs or text usernames.Example: `1001` |
|  |  |  |  |
|  |  | **Auditd Rules:** Refers to the log data collected by the Linux Audit Daemon, which is a core component of security auditing. It records a detailed, chronological trail of system events based on a set of pre-configured rules. | • **Command:**• **Executed by:** Entries are either numeric UIDs or text usernames.Example: `1001`• **Auditd List:** |
|  |  |  |  |
|  |  | **System-Wide Configuration:** Key-value pairs parsed from various configuration files within the `/etc` directory, such as `/etc/resolv.conf` for DNS settings. This artifact helps understand the system's network and operational configuration. | **Source:** regular expression (case-insensitive)Example: `[0-9A-F]{8}.exe` |
|  |  |  |  |
|  |  | **File Listing:** A plain text file used in digital forensics to create a detailed timeline of a file system activity. | • **File Name:** regular expression (case-sensitive)Example: `[0-9A-F]{8}`• **User Id:** Entries are either numeric UIDs or text usernames.Example: `100001`• **Group Id:** Entries are either numeric GIDs or text group names.Example: `0, 1` |
|  |  |  |  |
|  |  | **Files & Processes:** The artifact lists the files opened by the processes. This listing is essential for mapping a process directly to the files, loaded libraries, and network sockets it's using, which can immediately reveal hidden activities or active connections. | • **File Name:** regular expression (case-sensitive)Example: `[0-9A-F]{8}`• **User Id:** Entries are either numeric UIDs or text usernames.Example: `100001` |
|  |  |  |  |
|  |  | **System Configuration Files:** Shell profile files (for example, `.bashrc`, `.profile`) that contain commands and configurations executed at session startup. They are analyzed for persistence mechanisms, aliases, and malicious environment modifications. | None required |
|  |  | **Service Status:** Lists system daemons or services (for example, from systemd). Analyzing these is key to understanding which long-running processes are configured on the system and to spot malicious or unnecessary services. | • **File Name:** regular expression (case-sensitive)Example: `[0-9A-F]{8}`• **Path:** file pathExample: `/usr/local/share/`*/bin/*• **Command:** |
|  |  |  |  |
