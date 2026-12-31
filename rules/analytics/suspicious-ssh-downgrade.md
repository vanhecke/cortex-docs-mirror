# Suspicious SSH Downgrade
Sev: Low
Tactic: Lateral Movement (TA0008); Defense Impairment (TA0112)
Tech: Remote Services (T1021); Downgrade Attack (T1689)
ReqData: Palo Alto Networks Firewall EAL Logs
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-ssh-downgrade

## Description

The endpoint asked for an ssh downgrade, ssh downgrade may enable attackers to perform attacks such as data decryption, man in the middle, session hijack, replay attack and more.

## Attacker's goals

Attackers may attempt to move laterally over the network by exploiting problems in a lower version of SSH.

## Investigative actions

Audit the authentication attempts in the SSH server from the alerted host. If the source host authenticated to the SSH server, it may indicate that the attacker managed to connect to the remote host maliciously.

## Variations (fields that differ from the rule above)

### A Host Performed an SSH Downgrade For The First Time In The Last 30 Days

**Description:**
The endpoint asked for an ssh downgrade, ssh downgrade may enable attackers to perform attacks such as data decryption, man in the middle, session hijack, replay attack and more. With a lower version than the source host used in the past.

### A Target Server Performed an SSH Downgrade For The First Time In The Last 30 Days

**Description:**
The endpoint asked for an ssh downgrade, ssh downgrade may enable attackers to perform attacks such as data decryption, man in the middle, session hijack, replay attack and more. With a lower version than the remote host used in the past.
