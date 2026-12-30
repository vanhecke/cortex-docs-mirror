# Rare DCOM RPC activity

ID: analytics/rare-dcom-rpc-activity
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Distributed Component Object Model (T1021.003)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics

The endpoint performed abnormal DCOM RPC activity to a remote host.

## Goal

Attackers may attempt to gain persistence or move laterally over the network by executing code on remote hosts using the DCOM RPC interface. The DCOM RPC interface is used to remotely invoke registered COM applications on remote hosts.

## Response

Review the action of the initiated COM application on the remote host. Correlate the RPC call from the source host and understand which software initiated it.* Verify that this isn't IT activity.

## Variation 1: Rare DCOM RPC activity

Severity: Low
