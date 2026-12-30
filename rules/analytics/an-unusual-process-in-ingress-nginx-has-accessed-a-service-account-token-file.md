# An unusual process in ingress-nginx has accessed a service-account token file

ID: analytics/an-unusual-process-in-ingress-nginx-has-accessed-a-service-account-token-file
Severity: High
Type: analytics
MITRE: Exploit Public-Facing Application (T1190), Unsecured Credentials (T1552)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Cloud
Tags: Kubernetes - AGENT, Containers

An unusual process in ingress-nginx has read a service-account token.

## Goal

An attacker is attempting to gain unauthorized access by leveraging valid credentials.

## Response

Check if the process is intended to preform these actions.
