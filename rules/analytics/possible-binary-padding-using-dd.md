# Possible binary padding using dd

ID: analytics/possible-binary-padding-using-dd
Severity: Informational
Type: analytics_bioc
MITRE: Obfuscated Files or Information: Binary Padding (T1027.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

A suspicious dd command ran and added data to a binary. This may indicate binary padding to change the hash of a file.

## Goal

An adversary may use binary padding to avoid hash-based blacklists and static antivirus signatures.

## Response

Check the padded file and try to understand the impact of padding this specific binary.
