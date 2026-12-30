# Unique client computer model was detected via MS-Update protocol

ID: analytics/unique-client-computer-model-was-detected-via-ms-update-protocol
Severity: Informational
Type: analytics_bioc
MITRE: Hardware Additions (T1200)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Firewall EAL Logs

A unique client computer model was detected via MS-Update protocol.

## Goal

The Windows Server Update Services enable machines to discover and download software updates from a dedicated update server while providing the necessary client characteristics to install the suitable client version and build. Characteristics may consist of computer model, BIOS version and architecture. A unique computer model in the network may indicate an unauthorized and unmanaged connection to the internal network.

## Response

Inspect the legitimacy of the host and its hardware components. Verify that this host is not a newly deployed end-point or virtual machine as part of a legitimate IT activity.
