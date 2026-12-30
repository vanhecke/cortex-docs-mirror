# Suspicious SSH Downgrade

ID: analytics/suspicious-ssh-downgrade
Severity: Low
Type: analytics_bioc
MITRE: Remote Services (T1021), Downgrade Attack (T1689)
Tactics: Lateral Movement (TA0008), Defense Impairment (TA0112)
Data sources: Palo Alto Networks Firewall EAL Logs
Tags: NDR Lateral Movement Analytics

The endpoint asked for an ssh downgrade, ssh downgrade may enable attackers to perform attacks such as data decryption, man in the middle, session hijack, replay attack and more.

## Goal

Attackers may attempt to move laterally over the network by exploiting problems in a lower version of SSH.

## Response

Audit the authentication attempts in the SSH server from the alerted host. If the source host authenticated to the SSH server, it may indicate that the attacker managed to connect to the remote host maliciously.

## Variation 1: A Host Performed an SSH Downgrade For The First Time In The Last 30 Days

Name: A Host Performed an SSH Downgrade For The First Time In The Last 30 Days
Description: The endpoint asked for an ssh downgrade, ssh downgrade may enable attackers to perform attacks such as data decryption, man in the middle, session hijack, replay attack and more. With a lower version than the source host used in the past.

## Variation 2: A Target Server Performed an SSH Downgrade For The First Time In The Last 30 Days

Name: A Target Server Performed an SSH Downgrade For The First Time In The Last 30 Days
Description: The endpoint asked for an ssh downgrade, ssh downgrade may enable attackers to perform attacks such as data decryption, man in the middle, session hijack, replay attack and more. With a lower version than the remote host used in the past.
