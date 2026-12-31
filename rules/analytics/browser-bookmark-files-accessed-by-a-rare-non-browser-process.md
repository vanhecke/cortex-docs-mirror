# Browser bookmark files accessed by a rare non-browser process
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Browser Information Discovery (T1217)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/browser-bookmark-files-accessed-by-a-rare-non-browser-process

## Description

Browser bookmark files accessed by a rare non-browser process.

## Attacker's goals

Accessing these files is done by attackers to collect information about the endpoint.

## Investigative actions

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity.
