# Access to Kubernetes CA certificate file
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/access-to-kubernetes-ca-certificate-file

## Description

A process accessed a Kubernetes CA certificate file.

## Attacker's goals

Make API calls against the Kubernetes cluster.

## Investigative actions

Look for additional suspicious activities. Verify if the exposed certificate was used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed certificate.

## Variations (fields that differ from the rule above)

### Access to Kubernetes CA certificate file by an unusual process
Sev: Low

**Description:**
A process accessed a Kubernetes CA certificate file for the first time.
