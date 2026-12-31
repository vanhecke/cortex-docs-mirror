# Rare Scheduled Task RPC activity from a rarely seen host
Sev: Low
Tactic: Lateral Movement (TA0008); Persistence (TA0003)
Tech: Remote Services (T1021); Scheduled Task/Job (T1053)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics, NDR Unmanaged Subnet Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-scheduled-task-rpc-activity-from-a-rarely-seen-host

## Description

The endpoint performed abnormal Scheduled Task RPC activity to a remote host.

## Attacker's goals

Attackers may attempt to gain persistence or move laterally over the network by executing code on remote hosts using scheduled tasks. The ITaskSchedulerService RPC interface is used to create and manage scheduled tasks on a local or remote host.

## Investigative actions

Review the action of the created scheduled task on the remote host. Correlate the RPC call from the source host and understand which software initiated it. Verify that this isn't IT activity.

## Variations (fields that differ from the rule above)

### Rare Scheduled Task RPC activity from a rarely seen host on a VPN client subnet
