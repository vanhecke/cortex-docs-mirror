# Unusual process accessed web browser credentials
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores: Credentials from Web Browsers (T1555.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-web-browser-credentials

## Description

An unusual process has accessed a web browser credentials file.

## Attacker's goals

Obtain access to credentials (such as cached logins) stored in the web browser.

## Investigative actions

Determine whether it is legitimate for the process to access web browser credential data directly. Analyze the process/application that accessed the credentials. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials cached in the web browser.

## Variations (fields that differ from the rule above)

### Unusual process accessed web browser credentials and executed by a terminal process
Sev: High

### Unusual unsigned process accessed web browser credentials, initiated by an AI agent
Sev: Low

### Unusual unsigned process accessed web browser credentials
Sev: Low
