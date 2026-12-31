# Space after filename
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading: Space after Filename (T1036.006)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/space-after-filename

## Description

A file was created or renamed to have a space at the end of its name.

## Attacker's goals

Attackers may try to change the extension of the file to evade detection.

## Investigative actions

Verify that this isn't IT activity. Look for other hosts executing similar commands.
