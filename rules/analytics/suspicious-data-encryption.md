# Suspicious data encryption

ID: analytics/suspicious-data-encryption
Severity: Low
Type: analytics_bioc
MITRE: Data Encrypted for Impact (T1486), Obfuscated Files or Information: Encrypted/Encoded File (T1027.013)
Tactics: Impact (TA0040), Stealth (TA0005)
Data sources: XDR Agent

Known applications were used to encrypt data within a machine's local file system.

## Goal

Damage or hide data on the local file system.

## Response

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.
