# Rare Remote Service (SVCCTL) RPC activity
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-remote-service-svcctl-rpc-activity

## Description

The endpoint performed abnormal RPC activity via Service Control Manager interface to a remote host.

## Attacker's goals

Attackers may attempt to gain persistence or move laterally over the network by executing code on remote hosts using services. The service control manager RPC interface is used to create and start services on a local or a remote host.

## Investigative actions

Review the action of services.exe on the remote host where possible. Correlate the RPC call from the source host and understand which software initiated it.* Verify that this isn't IT activity.

## Variations (fields that differ from the rule above)

### Rare remote service creation and initiation via Remote Service (SVCCTL) RPC interface
Sev: Medium

**Description:**
The endpoint performed abnormal service creation and initiation via Remote Service (SVCCTL) RPC interface to a remote host.

### Rare remote service change or creation via Remote Service (SVCCTL) RPC interface
Sev: Medium

**Description:**
The endpoint performed abnormal service creation via Remote Service (SVCCTL) RPC interface to a remote host.

### Rare Remote Service (SVCCTL) RPC activity
Sev: Low
