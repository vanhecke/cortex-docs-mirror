# An unusual process in ingress-nginx has accessed a service-account token file
Sev: High
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Exploit Public-Facing Application (T1190); Unsecured Credentials (T1552)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Cloud
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-unusual-process-in-ingress-nginx-has-accessed-a-service-account-token-file

## Description

An unusual process in ingress-nginx has read a service-account token.

## Attacker's goals

An attacker is attempting to gain unauthorized access by leveraging valid credentials.

## Investigative actions

Check if the process is intended to preform these actions.
