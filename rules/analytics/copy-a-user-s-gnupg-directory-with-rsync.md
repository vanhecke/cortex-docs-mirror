# Copy a user's GnuPG directory with rsync
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Private Keys (T1552.004)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/copy-a-user-s-gnupg-directory-with-rsync

## Description

Copy a user's GnuPG (.gnupg) directory on to a staging folder using the 'find' and 'rsync' commands.

## Attacker's goals

Adversaries may use the rsync tool to exfiltrate secrets.

## Investigative actions

[shared B0244]
