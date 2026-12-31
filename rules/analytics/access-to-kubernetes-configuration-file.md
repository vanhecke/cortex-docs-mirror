# Access to Kubernetes configuration file
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Sensitive File Access Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/access-to-kubernetes-configuration-file

## Description

A process accessed a Kubernetes node configuration file.

## Attacker's goals

Gain access to the Kubernetes environment.

## Investigative actions

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variations (fields that differ from the rule above)

### Access to Kubernetes configuration file by an unusual process
Sev: Low

### Access to Kubernetes configuration file in a suspicious Kubernetes context
Sev: Low
