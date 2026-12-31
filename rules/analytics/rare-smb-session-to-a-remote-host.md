# Rare SMB session to a remote host
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/rare-smb-session-to-a-remote-host

## Description

The endpoint performed a rare SMB activity to a remote host.

## Attacker's goals

Attackers may use the SMB protocol in an attempt to move laterally in the network, and expand their foothold in the organization.

## Investigative actions

Check whether the username used in the SMB connection is legitimate. Verify that this isn't IT activity.

## Variations (fields that differ from the rule above)

### Rare SMB session to a remote host
Sev: Informational
