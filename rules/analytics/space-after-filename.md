# Space after filename

ID: analytics/space-after-filename
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading: Space after Filename (T1036.006)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A file was created or renamed to have a space at the end of its name.

## Goal

Attackers may try to change the extension of the file to evade detection.

## Response

Verify that this isn't IT activity. Look for other hosts executing similar commands.
