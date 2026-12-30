# Browser bookmark files accessed by a rare non-browser process

ID: analytics/browser-bookmark-files-accessed-by-a-rare-non-browser-process
Severity: Informational
Type: analytics_bioc
MITRE: Browser Information Discovery (T1217)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Browser bookmark files accessed by a rare non-browser process.

## Goal

Accessing these files is done by attackers to collect information about the endpoint.

## Response

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity.
