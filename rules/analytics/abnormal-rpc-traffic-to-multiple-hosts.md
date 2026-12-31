# Abnormal RPC traffic to multiple hosts
Sev: Low
Tactic: Reconnaissance (TA0043)
Tech: Active Scanning (T1595); Active Scanning: Vulnerability Scanning (T1595.002)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-rpc-traffic-to-multiple-hosts

## Description

The endpoint performed unfamiliar RPC activity to multiple hosts.

## Attacker's goals

An adversary may enumerate different protocols to gain information and plan its lateral movement over the network.

## Investigative actions

Check if the host is a newly deployed server that provides RPC based services to multiple hosts. Verify the legitimacy of the actor process (and its causality) that initiated this RPC traffic.

## Variations (fields that differ from the rule above)

### Abnormal RPC traffic to multiple IPs
Sev: Informational
