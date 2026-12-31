# Rare SSH Session
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/rare-ssh-session

## Description

Secure Shell (SSH) provides a secure means of remote administration. Attackers can use valid SSH credentials and keys to remotely connect to endpoints running the SSH service.

## Attacker's goals

Secure Shell (SSH) provides a secure means of remote administration. Attackers can use valid SSH credentials and keys to remotely connect to endpoints running the SSH service.

## Investigative actions

Verify that the process is allowed in the organization. Check if the user should access the destination and whether the session was successful or not.
