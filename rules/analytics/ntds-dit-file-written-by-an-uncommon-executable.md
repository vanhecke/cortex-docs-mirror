# NTDS.dit file written by an uncommon executable

ID: analytics/ntds-dit-file-written-by-an-uncommon-executable
Severity: Low
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003), OS Credential Dumping: NTDS (T1003.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

The Active Directory database file was written by an uncommon process to a non-default location.

## Goal

Dump the sensitive contents of the database to masquerade as legitimate domain users.

## Response

Investigate the nature of the process writing the sensitive file. Is it a standard backup procedure? Check the path the file was written to. Is it local? Are there other relevant artifacts in this location?

## Variation 1: NTDS.dit file written by a remote actor

Name: NTDS.dit file written by a remote actor
Severity: High
Description: The Active Directory database file was written to the disk by a remote actor.

## Variation 2: NTDS.dit file written by a rare executable to a suspicious path

Name: NTDS.dit file written by a rare executable to a suspicious path
Severity: High
Description: The Active Directory database file was written by a rare process to a suspicious path.

## Variation 3: NTDS.dit file written by a rare executable

Name: NTDS.dit file written by a rare executable
Severity: Medium
Description: The Active Directory database file was written by a rare process to a non-default location.
