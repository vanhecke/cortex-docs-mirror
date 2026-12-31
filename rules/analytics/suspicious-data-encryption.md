# Suspicious data encryption
Sev: Low
Tactic: Impact (TA0040); Stealth (TA0005)
Tech: Data Encrypted for Impact (T1486); Obfuscated Files or Information: Encrypted/Encoded File (T1027.013)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-data-encryption

## Description

Known applications were used to encrypt data within a machine's local file system.

## Attacker's goals

Damage or hide data on the local file system.

## Investigative actions

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.
