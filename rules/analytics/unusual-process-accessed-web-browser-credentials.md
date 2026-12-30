# Unusual process accessed web browser credentials

ID: analytics/unusual-process-accessed-web-browser-credentials
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores: Credentials from Web Browsers (T1555.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics

An unusual process has accessed a web browser credentials file.

## Goal

Obtain access to credentials (such as cached logins) stored in the web browser.

## Response

Determine whether it is legitimate for the process to access web browser credential data directly. Analyze the process/application that accessed the credentials. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials cached in the web browser.

## Variation 1: Unusual process accessed web browser credentials and executed by a terminal process

Name: Unusual process accessed web browser credentials and executed by a terminal process
Severity: High

## Variation 2: Unusual unsigned process accessed web browser credentials, initiated by an AI agent

Name: Unusual unsigned process accessed web browser credentials, initiated by an AI agent
Severity: Low

## Variation 3: Unusual unsigned process accessed web browser credentials

Name: Unusual unsigned process accessed web browser credentials
Severity: Low
