# Abnormal sensitive RPC traffic to multiple hosts from a rarely seen host
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics, NDR Unmanaged Subnet Analytics
ActP: 14 Days
TestP: 5 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-sensitive-rpc-traffic-to-multiple-hosts-from-a-rarely-seen-host

## Description

The endpoint performed unfamiliar RPC activity to multiple hosts using a known sensitive interface.

## Attacker's goals

An adversary may enumerate different protocols to gain information and plan its lateral movement over the network.

## Investigative actions

Check if the host is a newly deployed server that provides RPC based services to multiple hosts. Verify the legitimacy of the actor process (and its causality) that initiated this RPC traffic.

## Variations (fields that differ from the rule above)

### Abnormal sensitive RPC traffic to multiple hosts from a rarely seen host on a VPN client subnet
