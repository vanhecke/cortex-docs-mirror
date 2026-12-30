# Abnormal sensitive RPC traffic to multiple hosts from a rarely seen host

ID: analytics/abnormal-sensitive-rpc-traffic-to-multiple-hosts-from-a-rarely-seen-host
Severity: Low
Type: analytics
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent with eXtended Threat Hunting (XTH)
Tags: NDR Lateral Movement Analytics, NDR Unmanaged Subnet Analytics

The endpoint performed unfamiliar RPC activity to multiple hosts using a known sensitive interface.

## Goal

An adversary may enumerate different protocols to gain information and plan its lateral movement over the network.

## Response

Check if the host is a newly deployed server that provides RPC based services to multiple hosts. Verify the legitimacy of the actor process (and its causality) that initiated this RPC traffic.

## Variation 1: Abnormal sensitive RPC traffic to multiple hosts from a rarely seen host on a VPN client subnet

Name: Abnormal sensitive RPC traffic to multiple hosts from a rarely seen host on a VPN client subnet
