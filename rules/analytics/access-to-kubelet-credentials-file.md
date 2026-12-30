# Access to kubelet credentials file

ID: analytics/access-to-kubelet-credentials-file
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics

A process accessed a kubelet credentials file.

## Goal

Impersonate the node agent to gain control over the cluster.

## Response

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variation 1: Access to kubelet credentials file by an unusual process

Name: Access to kubelet credentials file by an unusual process
Severity: Low
Description: A process accessed a kubelet credentials file for the first time.
