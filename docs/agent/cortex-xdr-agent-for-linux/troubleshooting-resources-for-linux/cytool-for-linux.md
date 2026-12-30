# Cytool for Linux

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for Linux > Troubleshooting Resources for Linux > Cytool for Linux
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-linux/troubleshooting-resources-for-linux/cytool-for-linux
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: Cytool is a command-line tool integrated into the Cortex XDR agent that enables you to query and manage both basic and advanced functions of the agent.
Cytool is a command-line tool that is integrated into the Cortex XDR agent that enables you to query and manage both basic and advanced functions of the agent. Unless stated otherwise, changes you make using Cytool take effect when the agent receives the next heartbeat communication (every five minutes) from Cortex XDR.

The following table displays the Cytool options available on Linux endpoints. Where there is a password required for admin commands, this is the same password as was defined as the Uninstall Password.

> **Note:** ### Note
>
> **Note:** Since Cortex XDR agent 7.6, the `pmd` process includes and replaces the `trapsd` process.

- Command Option: Description
- adaptive_policy: `interval` —Sets a recalculation interval override (in seconds), or reset an override. Options are: `seconds`, `policy`
- adaptive_policy: `collect_stats` —Initiates a collection of internal statistics
- adaptive_policy: `recalc` —Triggers a recalculation of the adaptive policy
- adaptive_policy: `query` —Queries the current interval and APEX
- anti_malware: `version` — Input: `query`
- anti_malware: `cache` — Input: `print` `status`
- anti_malware: la, wf, and ltee are for internal use
- cert_enforcement: `query` —Displays current enforcement status
- cert_enforcement: `disable` —Forcibly disables enforcement
- cert_enforcement: `policy` —Sets enforcement by policy
- cert_enforcement: `import ` —Imports a proprietary certificate in PEM format as root CA
- cert_enforcement: `import clear` —Clears all custom root CA certificates
- checkin: Initiate check-in to the server. Usage: `cytool checkin` To verify the check in, view the check-in time on the Cortex XDR agent console.
- connectivity_test: Perform a connectivity test to Cortex XDR servers. Usage: `cytool connectivity_test [request_count]`
- dump: `cytool dump enable`
- dump: `cytool dump disable`
- dump: `cytool dump restore`
- endpoint_tags: `add`—Adds tags to the endpoint tags.
- endpoint_tags: `remove`—Removes the given tags from the list of endpoint tags.
- endpoint_tags: `list`—Displays the available endpoint tags.
- endpoint_tags: `cytool endpoint_tags add "tag1[,tag2,...,tagN]"`
- endpoint_tags: `cytool endpoint_tags remove "tag1[,tag2,...,tagN]"`
- endpoint_tags: `cytool endpoint_tags list`
- enum: Enumerate protected processes. Usage: `cytool enum` For example: ``` root@ubuntu: cytool enum ----------------------------------- Cortex XDR list of protected processes: ----------------------------------- PID CMD                           UID 1098 /usr/sbin/cron -f               0 1131 /usr/sbin/rsyslogd -n         104 ```To view processes for all users including those initiated by the operating system, specify the `/a` option. &gt; **Note:** &gt; If you change the action mode for protected processes in the Exploit Security Profile in Cortex XDR, you must restart the protected processes for the security policy to be enforced on the processes and its forked processes; only then you will see them on this list.
- event_collection: Stop or start event collection status (EDR/DSE). Usage: `cytool event_collection ` Options are: `query`, `enable`, `disable`, `logstat.`
- health: Shows the agent status, protection level and connectivity.
- -h --help: Displays the available help information
- import suex: Import pre-downloaded content or local support exceptions. Used for solving specific problems with a support representative.
- isolate stop: Release machine from network isolation.
- last_checkin: Display last successful check-in time.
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
- log: <components> is `all` or one or more of the following agent components: `authorized`, `pmd`, `cortex xdr`, `kproc-ctrl`.</components>
- log collect: Generate support file archive of all logs in a TGZ file.
- persist: `list`—List the local databases on the endpoint.
- persist: `export [ | ]`—Export database table to a file in the `/Library/Application Support/PaloAltoNetworks/Traps/bin/` directory.
- persist: `import [ | ] `—Add records in a JSON file to the database.
- persist: `print  | `—Print the database, in comma-separated values (CSV) format, to the command prompt.
- queryall: The cytool queryall command displays a list of imported certificates, for troubleshooting purposes.
- reconnect: `cytool reconnect`—Reconnects the Cortex XDR agent to the management application on the server.
- reconnect: `cytool reconnect [force `
- runtime: —Change startup runtime action for an agent component. Options are: `start`, `stop`, `query`. The query option displays the startup status for each component.
- runtime: —Target components for which to set the runtime action, or `all` components. To change the runtime action for multiple components, list them with spaces separating each component. Options: `cortex xdr`, `authorized`, `pmd`, `kproc-ctrl`
- scan: Perform Scan operations on the endpoint. Options: `start`, `stop`, `query`
- startup: —Change startup action for an agent component. Options are: `enable`, `disable`, `query`. The query option displays the startup status for each component.
- startup: <component>—Target component for which to set the startup action. To change the startup action for multiple components, list them with spaces separating each component. Options are: `cortex xdr`, `authorized`, `pmd`, `kproc-ctrl`</component>
