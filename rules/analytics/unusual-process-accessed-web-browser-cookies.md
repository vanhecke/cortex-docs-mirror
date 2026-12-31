# Unusual process accessed web browser cookies
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal Web Session Cookie (T1539)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-web-browser-cookies

## Description

An unusual process has accessed a web browser's session cookie store.

## Attacker's goals

Obtain access to or hijack sessions to websites stored in the web browser's cookies.

## Investigative actions

Determine whether it is legitimate for the process to access session cookies directly. Analyze the process/application that accessed the cookie store. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials cached in the web browser/cookie store.

## Variations (fields that differ from the rule above)

### Unusual unsigned process accessed web browser cookies, initiated by an AI agent
Sev: Low

### Unusual unsigned process accessed web browser cookies
Sev: Low
