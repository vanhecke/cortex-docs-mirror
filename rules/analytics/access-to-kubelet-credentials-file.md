# Access to kubelet credentials file
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/access-to-kubelet-credentials-file

## Description

A process accessed a kubelet credentials file.

## Attacker's goals

Impersonate the node agent to gain control over the cluster.

## Investigative actions

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variations (fields that differ from the rule above)

### Access to kubelet credentials file by an unusual process
Sev: Low

**Description:**
A process accessed a kubelet credentials file for the first time.
