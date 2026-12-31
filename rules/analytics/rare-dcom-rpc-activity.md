# Rare DCOM RPC activity
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Distributed Component Object Model (T1021.003)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-dcom-rpc-activity

## Description

The endpoint performed abnormal DCOM RPC activity to a remote host.

## Attacker's goals

Attackers may attempt to gain persistence or move laterally over the network by executing code on remote hosts using the DCOM RPC interface. The DCOM RPC interface is used to remotely invoke registered COM applications on remote hosts.

## Investigative actions

Review the action of the initiated COM application on the remote host. Correlate the RPC call from the source host and understand which software initiated it.* Verify that this isn't IT activity.

## Variations (fields that differ from the rule above)

### Rare DCOM RPC activity
Sev: Low
