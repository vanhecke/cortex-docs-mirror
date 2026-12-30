# Cytool for Windows

Path: Cortex XDR Agent Administrator Guide > Cortex XDR agent for Windows > Troubleshooting resources for Windows > Cytool for Windows
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-windows/troubleshooting-resources-for-windows/cytool-for-windows
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: To manage Traps functions from the command line on Windows endpoints, use Cytool.
Cytool is a command-line interface (CLI) that is integrated into the Cortex XDR agent and enables you to query and manage both basic and advanced functions of the agent. Unless stated otherwise, changes you make using Cytool take effect when the agent receives the next heartbeat communication (every five minutes) from Cortex XDR.

On Windows endpoints, you can access Cytool using a Microsoft command prompt that you run as an administrator. Cytool is located in the `C:\Program Files\Palo Alto Networks\Traps` folder on the endpoint.

The following table displays the Cytool options available on Windows endpoints. Where there is a password required for admin commands, this is the same password as was defined as the Uninstall Password.

> **Note:** ### Note
>
> **Note:** Since the Cortex XDR agent 7.6 release for Windows, the cyserver.exe process includes and replaces the previous CyveraService.exe, tlaservice.exe, and twdservice.exe high-privileged processes.

- Command Option: Description
- adaptive_policy: `interval` —Sets a recalculation interval override (in seconds), or resets an override. Options are: seconds/policy.
- adaptive_policy: `collect_stats`—Initiates a collection of internal statistics.
- adaptive_policy: `recalc`—Triggers a recalculation of the adaptive policy.
- adaptive_policy: `query`—Querys the current interval and APEX.
- cert_enforcement: `query`—Displays current enforcement status
- cert_enforcement: `disable`—Forcibly disables enforcement
- cert_enforcement: `policy`—Sets enforcement by policy
- cert_enforcement: `import `—Imports a proprietary certificate in PEM format as root CA
- cert_enforcement: `import clear` —Clears all custom root CA certificates.
- checkin: Initiate check-in to the server. Usage: `cytool checkin` To verify the checkin, view the check-in time on the agent console.
- clean_and_install: `{"ExecutionMode":0}` — Removes and reinstalls the current version of the agent.
- clean_and_install: `{"ExecutionMode":1}` — Attempts to upgrade to the desired version and stops if the upgrade fails.
- clean_and_install: `{"ExecutionMode":2}` — (Default) Attempts to upgrade to the desired version and falls back to reinstalling the current version if the upgrade fails.
- edr: Display EDR stats collected on the endpoint. Usage: `cytool edr stats`
- endpoint_tags: `add`—Adds tags to the endpoint tag list.
- endpoint_tags: `remove`—Removes the given tags from the list of endpoint tags.
- endpoint_tags: `list`—Displays the available list of endpoint tags.
- endpoint_tags: `cytool endpoint_tags add "tag1[,tage2,...,tagN]"`
- endpoint_tags: `cytool endpoint_tags remove "tag1[,tage2,...,tagN]"`
- endpoint_tags: `cytool endpoint_tags list "tag1[,tage2,...,tagN]"`
- enum: Enumerate protected processes. Usage: `cytool enum` &gt; **Note:** &gt; If you change the action mode for protected processes in the Exploit Security Profile in Cortex XDR, you must restart the protected processes for the security policy to be enforced on the processes and its forked processes, and only then you will see them on this list.
- event_collection: `query`—Displays the current event collection status.
- event_collection: `enable`—Start or stop event collection as set by policy.
- event_collection: `disable`—Forcibly stops event collection.
- event_collection: `logstat`—Writes internal statistics to the log file.
- image: Display information about a PE file (executable or DLL). Usage: `cytool image ` For example: ``` C:\Program Files\Palo Alto Networks\Traps> cytool image json.dll Image Information Location: json.dll Size: 176.98 KB (181224 bytes) File SHA256: a46b8e1ad9a808fb09e7b79bd03b66a611d0c7aa71291c216be555af14d16421 Architecture: x86-64 Subsystem: Windows GUI PE Size: 156.00 KB (159744 bytes) PE SHA256: 8cbca46419bf7260c99aaa3c73a6944e97f5c5b053a8b88e9a17367439b08d7d ```
- imageprep: ``—The number of hours the scan is permitted to run before reporting an error.
- imageprep: ``—The number of minutes the agent can take to upload unknown files to Cortex XDR before reporting an error.
- imageprep: ``—Path to store the scan report. If no path is specified, Cytool saves the scan report to the local Cytool directory. To save files to this folder, you must first disable service protection using the `cytool protect disable` command.
- import: Import pre-downloaded content or local support exceptions. Used for solving specific problems with a support representative.
- info: To display the agent version, run the `cytool info` command without any additional arguments.
- info: To display additional details about the agent, such as the version of the default policy and the specific build number, add the query argument.
- isolate: Release endpoint from network isolation. Usage: `cytool isolate stop`
- last_checkin: Display the time of the last successful check-in. Usage: `cytool last_checkin`
- log: 0—Disable logging
- log: 1—Fatal
- log: 2—Critical
- log: 3—Error
- log: 4—Warning
- log: 5—Notice
- log: 6—Information
- log: 7—Debug
- log: 8—Trace
- payload_execution: `cytool payload_execution query`—Displays current payload execution status.
- payload_execution: `cytool payload_execution stop`—Stops payload execution.
- persist: `list`—Lists the local databases on the endpoint.
- persist: `export [ | ]`—Exports the database table to a file in the `C:\Users<user>\Documents\PaloAltoNetworks\Traps\cytool` directory.
- persist: `import [ | ]` <file name="">—Adds the records in a JSON file to the database.</file>
- persist: `print  |  [csv]`—Prints the records in the database to a CSV file.
- policy: Options are: `query`—Displays the current applied policy for the process. `compare` —Compares the policy against the policy for another process, or against the default policy.
- policy: ``—Either the process name or process ID (PID).
- protect: —Changes protection for an agent feature. Options are: `enable` `disable` `policy` `query` The query option displays the protection status for each feature.
- protect: —Specifies the feature for which you want to change the protection status. Options are: `Process`, for agent core processes `Registry`, for agent registry keys `File`, for agent files `Service`, for agent services `Pipe`, for protection of agent pipes.
- proxy: `cytool proxy query`—Displays the current status of cloud-defined proxy settings.
- proxy: `cytool proxy set `—Sets cloud-defined proxy settings to the proxies defined in . For example: `cytool proxy set "192.168.50.1:8080,192.168.60.2:808"`
- proxy: `cytool proxy set ""`—Disables cloud-defined proxy.
- quarantine: `cytool quarantine list`—Lists all quarantined files.
- quarantine: `cytool restore  []`—Restores files to their original location or to a path, if specified, by specifying the file ID.
- queryall: Display a list of imported certificates for troubleshooting purposes.
- reconnect: `cytool reconnect`—Reconnects the Cortex XDR agent to the management application on the server.
- reconnect: `cytool reconnect [force `
- runtime: —Changes startup runtime action for an agent component. Options are: `start`, `stop`, and `query`. The query option displays the startup status for each component.
- runtime: —Specifies the component for which you want to change the runtime action, or you can specify all components by not including any in this command. To change the runtime action for a subset of components, list them with spaces separating each component. Options are: `cyverak`, `cyvrmtgn`, `cyvrfsfd`, and `cyserver`.
- scan: `start`—Scans the endpoint for malware.
- scan: `stop`—Stops a scan.
- scan: `query`—Displays the progress if a system scan is active.
- scan: `last_scan_time`—Displays the last time a scan was done.
