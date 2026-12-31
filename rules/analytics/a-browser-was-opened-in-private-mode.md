# A browser was opened in private mode
Sev: Informational
Tactic: Stealth (TA0005); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Hide Artifacts (T1564)
ReqData: XDR Agent
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-browser-was-opened-in-private-mode

## Description

A browser was opened in private mode, which may indicate an attempt to cover tracks.

## Attacker's goals

A browser was opened in private mode. Users might use private mode if they wish to stay anonymous online or hide their search and browsing history.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert.
