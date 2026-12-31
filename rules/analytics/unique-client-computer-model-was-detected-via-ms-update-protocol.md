# Unique client computer model was detected via MS-Update protocol
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Hardware Additions (T1200)
ReqData: Palo Alto Networks Firewall EAL Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/unique-client-computer-model-was-detected-via-ms-update-protocol

## Description

A unique client computer model was detected via MS-Update protocol.

## Attacker's goals

The Windows Server Update Services enable machines to discover and download software updates from a dedicated update server while providing the necessary client characteristics to install the suitable client version and build. Characteristics may consist of computer model, BIOS version and architecture. A unique computer model in the network may indicate an unauthorized and unmanaged connection to the internal network.

## Investigative actions

Inspect the legitimacy of the host and its hardware components. Verify that this host is not a newly deployed end-point or virtual machine as part of a legitimate IT activity.
