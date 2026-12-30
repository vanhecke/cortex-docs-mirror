# Rare Scheduled Task RPC activity

ID: analytics/rare-scheduled-task-rpc-activity
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services (T1021), Scheduled Task/Job (T1053)
Tactics: Lateral Movement (TA0008), Persistence (TA0003)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics

The endpoint performed abnormal Scheduled Task RPC activity to a remote host.

## Goal

Attackers may attempt to gain persistence or move laterally over the network by executing code on remote hosts using scheduled tasks. The ITaskSchedulerService RPC interface is used to query and manage services on a local or remote host.

## Response

Review the action of the created scheduled task on the remote host. Correlate the RPC call from the source host and understand which software initiated it.* Verify that this isn't IT activity.

## Variation 1: Rare remote task registration and creation via Scheduled Task RPC interface

Name: Rare remote task registration and creation via Scheduled Task RPC interface
Severity: Medium
Description: The endpoint performed abnormal task registration and creation via Scheduled Task RPC interface to a remote host.

## Variation 2: Rare remote task creation via Scheduled Task RPC interface

Name: Rare remote task creation via Scheduled Task RPC interface
Severity: Medium
Description: The endpoint performed abnormal task registration or creation via Scheduled Task RPC interface to a remote host.

## Variation 3: Rare Scheduled Task RPC activity

Severity: Low
