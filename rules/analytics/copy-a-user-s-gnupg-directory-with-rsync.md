# Copy a user's GnuPG directory with rsync

ID: analytics/copy-a-user-s-gnupg-directory-with-rsync
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials: Private Keys (T1552.004)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Copy a user's GnuPG (.gnupg) directory on to a staging folder using the 'find' and 'rsync' commands.

## Goal

Adversaries may use the rsync tool to exfiltrate secrets.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
