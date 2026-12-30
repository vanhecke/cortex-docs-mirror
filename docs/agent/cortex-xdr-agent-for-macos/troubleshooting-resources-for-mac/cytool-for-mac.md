# Cytool for Mac

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for MacOS > Troubleshooting Resources for Mac > Cytool for Mac
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-macos/troubleshooting-resources-for-mac/cytool-for-mac
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: In addition to being available for Windows and Linux endpoints, Cytool is also available for Mac endpoints.
Cytool is a command-line interface that is integrated into the Cortex XDR agent that enables you to query and manage both basic and advanced functions of the agent. Unless stated otherwise, changes you make using Cytool take effect when the agent receives the next heartbeat communication (every five minutes) from Cortex XDR.

On Mac endpoints, access Cytool as a super user using a terminal. Cytool is located in the `/Library/Application Support/PaloAltoNetworks/Traps/bin` directory on the endpoint.

The following table displays the Cytool options available on Mac endpoints. For the Cytool admin commands that require a password, the password is the same as is defined as the Uninstall password.

> **Note:** ### Note
>
> **Note:** Since Cortex XDR agent 7.6, the `pmd` process includes and replaces the `trapsd` process.

- Command Option: Description
- cert_enforcement: `query` —Displays current enforcement status
- cert_enforcement: `disable` —Forcibly disables enforcement
- cert_enforcement: `policy`—Sets enforcement by policy
- cert_enforcement: `import `—Imports a proprietary certificate in PEM format as root CA
- cert_enforcement: `import clear`—Clears all custom root CA certificates.
- checkin: Initiate check-in to the server. Usage: `sudo ./cytool checkin` To verify the checkin, view the check-in time on the Cortex XDR agent console.
- connectivity_test: Perform a connectivity test to Cortex XDR servers. Usage: `cytool connectivity_test [request_count]`
- dump: Enable or disable dump generation or restore policy settings. ``` Traps-Mac:bin Traps$ sudo ./cytool dump enable Traps-Mac:bin Traps$ sudo ./cytool dump disable Traps-Mac:bin Traps$ sudo ./cytool dump restore ```
- endpoint_tags: `add`—Adds tags to the endpoint tags.
- endpoint_tags: `remove`—Removes the given tags from the list of endpoint tags.
- endpoint_tags: `list`—Displays the available endpoint tags.
- endpoint_tags: `Traps-Mac:bin Traps$ sudo ./cytool endpoint_tags add "tag1[,tag2,...,tagN]"`
- endpoint_tags: `Traps-Mac:bin Traps$ sudo ./cytool endpoint_tags remove "tag1[,tag2,...,tagN]"`
- endpoint_tags: `Traps-Mac:bin Traps$ sudo ./cytool endpoint_tags list`
- enum: Enumerate protected processes. Usage: `sudo ./cytool enum` For example: ``` Traps-Mac:bin Traps$ sudo ./cytool enum List of protected processes: Process name          Process ID             User Photos                2047            User1 Mail                2099            User2 ```**Note** &gt; **Note:** &gt; If you change the action mode for protected processes in the Exploit Security Profile in Cortex XDR, you must restart the protected processes for the security policy to be enforced on the processes and its forked processes, and only then you will see them on this list.
- -h --help: ``` Traps-Mac:bin Traps$ sudo ./cytool Usage: cytool cytool - Support tool Options: -h --help                                           Display help information. enum                                                List processes protected by Cortex XDR. startup query                                       List startup status for Cortex XDR agent and daemons. startup       Enable/Disable Cortex XDR agent and daemons after reboot. runtime query                                       List runtime status for agent, daemons, and kernel extensions. runtime           Start/Stop Cortex XDR agent, daemons, and kernel extensions immediately. persist list                                        Display persistent databases. persist export                   Export databases in JSON format. persist import        Import data into the database from the given JSON file. persist print  [csv]             Print database to the command prompt. log                  Set log level for the desired process. log collect                                         Generate support file archive. wakeup                                              Wake up from OS incompatibility state. dump                    Enable/Disable dump generation or restore policy settings. checkin                                             Update Cortex XDR from server. opswat   Check Cortex XDR Agent status and version. ```
- import suex: Import pre-downloaded content or local support exceptions. Used for solving specific problems with a support representative.
- isolate: Usage: `cytool isolate stop` Release endpoint from network isolation.
- log: is an integer value corresponding to the log level: - 0—Disable logging - 1—Fatal - 2—Critical - 3—Error - 4—Warning - 5—Notice - 6—Information - 7—Debug - 8—Trace
- log: 0—Disable logging
- log: 1—Fatal
- log: 2—Critical
- log: 3—Error
- log: 4—Warning
- log: 5—Notice
- log: 6—Information
- log: 7—Debug
- log: 8—Trace
- log: <components> is `all` or one or more of the following agent component: `authorized`, `pmd`, `cortex xdr`, `kproc-ctrl`.</components>
- opswat: `version`—Displays the version of the agent.
- opswat: `installed`—Displays the agent installation status: - `true` if the com.paloaltonetworks.pkg.cortx xdr package is installed. - `false` if the package is not installed. You must also supply the agent supervisor password to view the status.
- opswat: `true` if the com.paloaltonetworks.pkg.cortx xdr package is installed.
- opswat: `false` if the package is not installed. You must also supply the agent supervisor password to view the status.
- opswat: `running`—Displays the running status of agent daemons: true if running or false if not running.
- opswat: `protected`—Displays the applied policy status: true if applied or false if not applied.
- persist: `list`—List the local databases on the endpoint.
- persist: `export `*[*` | `*]*—Export database table to a file in the `/Library/Application Support/PaloAltoNetworks/Traps/bin/` directory.
- persist: `import `*[*` | `**`] `—Add records in a JSON file to the database.
- persist: `print `**` | `**—Print the database, in comma-separated values (CSV) format, to the command prompt.
- queryall: The cytool queryall command displays a list of imported certificates, for troubleshooting purposes.
- reconnect: `cytool reconnect`—Reconnects the Cortex XDR agent to the management application on the server.
- reconnect: `cytool reconnect [force ]`
- runtime: **—Change startup runtime action for an agent component. Options are: `start`, `stop`, `query`. The query option displays the startup status for each component.
- runtime: **—Target component for which to set the runtime action, or all components if no components are specified. To change the runtime action for multiple components, list them with spaces separating each component. Options are: `cortex xdr`, `authorized`, `pmd`, `kproc-ctrl`
- security_modules: Operation is one of the following: - `query` — Queries Security Module activity status - `enable`— Enables Security Module - `disable`— Disables Security Module - `policy`— Syncs the Security Module according to cloud-defined policy
- security_modules: `query` — Queries Security Module activity status
- security_modules: `enable`— Enables Security Module
- security_modules: `disable`— Disables Security Module
- security_modules: `policy`— Syncs the Security Module according to cloud-defined policy
- security_modules: Module options `self_prot` | `proc_ctrl` | `event_collection` | `dlprot` | `kpep` | `dlp` | `all`
- startup: **—Change startup action for an agent component. Options are: `enable`, `disable`, `query`. The query option displays the startup status for each component.
- startup: **—Target component for which to set the startup action. To change the startup action for multiple components, list them with spaces separating each component. Options are: `cortex xdr`, `authorized`, `pmd`, `kproc-ctrl`
- wakeup: Wake up the endpoint from an OS incompatibility state. `Traps-Mac:bin Traps$ sudo ./cytool wakeup SIGTERM caught`
