# Troubleshooting Resources for Mac

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for MacOS > Troubleshooting Resources for Mac
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-macos/troubleshooting-resources-for-mac
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: Refer to the following troubleshooting resources for the Cortex XDR agent for Mac.
- Resource: Description
- Processes: `/Applications/Cortex XDR.app/Contents/MacOS/Cortex XDR`
- Processes: `/Library/Application Support/PaloAltoNetworks/Traps/bin/pmd`
- Processes: `/Library/Application Support/PaloAltoNetworks/Traps/bin/authorized`
- Processes: `/Library/Application Support/PaloAltoNetworks/Traps/bin/Cortex XDR Agent.app/Contents/MacOS/Cortex XDR Agent`
- Processes: `com.paloaltonetworks.traps.securityextension`
- Processes: `com.paloaltonetworks.traps.networkextension`
- Processes: `/Library/Application Support/PaloAltoNetworks/Traps/download/content/cortex-xdr-payload`
- Cortex XDR agent installation log: Specifies any errors encountered during the installation of agent components. Use this log file when you need to troubleshoot installation issues. On Mac OS endpoints, the system records installation events in the global install log located at `/var/log/install.log`.
- Cortex XDR agent console log: Mac OS X 10.10 and OSX 10.11—`/var/log/traps/agent/`
- Cortex XDR agent console log: macOS 10.12 and later releases—View logs from the Console application in `/Library/Logs/PaloAltoNetworks/Cortex XDR/`.
- Cortex XDR agent service log: Mac OS X 10.10 and OSX 10.11—`/var/log/traps/`
- Cortex XDR agent service log: macOS 10.12 and later releases—View logs from the Console application in `/Library/Logs/PaloAltoNetworks/Cortex XDR/`.
- Supervisor Command Line Tool (cytool): Allows you to manage agent features and perform advanced troubleshooting on the local endpoint from a command line interface. For more information, see [Cytool for Mac](troubleshooting-resources-for-mac/cytool-for-mac.md).
