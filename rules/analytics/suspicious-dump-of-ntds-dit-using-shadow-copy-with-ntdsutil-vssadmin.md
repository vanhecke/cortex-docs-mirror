# Suspicious dump of ntds.dit using Shadow Copy with ntdsutil/vssadmin
Sev: High
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping: NTDS (T1003.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-dump-of-ntds-dit-using-shadow-copy-with-ntdsutil-vssadmin

## Description

Attackers may attempt to dump the ntds.dit file, which stores all Active Directory account information, to later extract passwords and hashes from it.

## Attacker's goals

Retrieve Active Directory data, to perform malicious activities such as lateral movement.

## Investigative actions

Check the initiator process for additional suspicious activity.
