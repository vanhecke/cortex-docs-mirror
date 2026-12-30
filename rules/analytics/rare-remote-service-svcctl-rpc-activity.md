# Rare Remote Service (SVCCTL) RPC activity

ID: analytics/rare-remote-service-svcctl-rpc-activity
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics

The endpoint performed abnormal RPC activity via Service Control Manager interface to a remote host.

## Goal

Attackers may attempt to gain persistence or move laterally over the network by executing code on remote hosts using services. The service control manager RPC interface is used to create and start services on a local or a remote host.

## Response

Review the action of services.exe on the remote host where possible. Correlate the RPC call from the source host and understand which software initiated it.* Verify that this isn't IT activity.

## Variation 1: Rare remote service creation and initiation via Remote Service (SVCCTL) RPC interface

Name: Rare remote service creation and initiation via Remote Service (SVCCTL) RPC interface
Severity: Medium
Description: The endpoint performed abnormal service creation and initiation via Remote Service (SVCCTL) RPC interface to a remote host.

## Variation 2: Rare remote service change or creation via Remote Service (SVCCTL) RPC interface

Name: Rare remote service change or creation via Remote Service (SVCCTL) RPC interface
Severity: Medium
Description: The endpoint performed abnormal service creation via Remote Service (SVCCTL) RPC interface to a remote host.

## Variation 3: Rare Remote Service (SVCCTL) RPC activity

Severity: Low
