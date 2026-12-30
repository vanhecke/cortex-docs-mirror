# Suspicious dump of ntds.dit using Shadow Copy with ntdsutil/vssadmin

ID: analytics/suspicious-dump-of-ntds-dit-using-shadow-copy-with-ntdsutil-vssadmin
Severity: High
Type: analytics_bioc
MITRE: OS Credential Dumping: NTDS (T1003.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Attackers may attempt to dump the ntds.dit file, which stores all Active Directory account information, to later extract passwords and hashes from it.

## Goal

Retrieve Active Directory data, to perform malicious activities such as lateral movement.

## Response

Check the initiator process for additional suspicious activity.
