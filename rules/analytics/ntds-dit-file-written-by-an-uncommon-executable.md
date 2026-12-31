# NTDS.dit file written by an uncommon executable
Sev: Low
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003); OS Credential Dumping: NTDS (T1003.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ntds-dit-file-written-by-an-uncommon-executable

## Description

The Active Directory database file was written by an uncommon process to a non-default location.

## Attacker's goals

Dump the sensitive contents of the database to masquerade as legitimate domain users.

## Investigative actions

Investigate the nature of the process writing the sensitive file. Is it a standard backup procedure? Check the path the file was written to. Is it local? Are there other relevant artifacts in this location?

## Variations (fields that differ from the rule above)

### NTDS.dit file written by a remote actor
Sev: High

**Description:**
The Active Directory database file was written to the disk by a remote actor.

### NTDS.dit file written by a rare executable to a suspicious path
Sev: High

**Description:**
The Active Directory database file was written by a rare process to a suspicious path.

### NTDS.dit file written by a rare executable
Sev: Medium

**Description:**
The Active Directory database file was written by a rare process to a non-default location.
