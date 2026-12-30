# Rare Scheduled Task RPC activity from a rarely seen host

ID: analytics/rare-scheduled-task-rpc-activity-from-a-rarely-seen-host
Severity: Low
Type: analytics_bioc
MITRE: Remote Services (T1021), Scheduled Task/Job (T1053)
Tactics: Lateral Movement (TA0008), Persistence (TA0003)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics, NDR Unmanaged Subnet Analytics

The endpoint performed abnormal Scheduled Task RPC activity to a remote host.

## Goal

Attackers may attempt to gain persistence or move laterally over the network by executing code on remote hosts using scheduled tasks. The ITaskSchedulerService RPC interface is used to create and manage scheduled tasks on a local or remote host.

## Response

Review the action of the created scheduled task on the remote host. Correlate the RPC call from the source host and understand which software initiated it. Verify that this isn't IT activity.

## Variation 1: Rare Scheduled Task RPC activity from a rarely seen host on a VPN client subnet

Name: Rare Scheduled Task RPC activity from a rarely seen host on a VPN client subnet
