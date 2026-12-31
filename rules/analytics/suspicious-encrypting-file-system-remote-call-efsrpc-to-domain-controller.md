# Suspicious Encrypting File System Remote call (EFSRPC) to domain controller
Sev: Medium
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material: Pass the Hash (T1550.002)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-encrypting-file-system-remote-call-efsrpc-to-domain-controller

## Description

An Encrypting File System Remote call (EFSRPC) was made to a domain controller.

## Attacker's goals

An attacker is attempting to steal credentials and move laterally within a network.

## Investigative actions

Check for suspicious processes on the host. Check if the source host is a vulnerability scanner. Look for following suspicious connections using the DC machine account.
