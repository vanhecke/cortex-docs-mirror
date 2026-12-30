# Unusual process accessed web browser cookies

ID: analytics/unusual-process-accessed-web-browser-cookies
Severity: Informational
Type: analytics_bioc
MITRE: Steal Web Session Cookie (T1539)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics

An unusual process has accessed a web browser's session cookie store.

## Goal

Obtain access to or hijack sessions to websites stored in the web browser's cookies.

## Response

Determine whether it is legitimate for the process to access session cookies directly. Analyze the process/application that accessed the cookie store. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials cached in the web browser/cookie store.

## Variation 1: Unusual unsigned process accessed web browser cookies, initiated by an AI agent

Name: Unusual unsigned process accessed web browser cookies, initiated by an AI agent
Severity: Low

## Variation 2: Unusual unsigned process accessed web browser cookies

Name: Unusual unsigned process accessed web browser cookies
Severity: Low
