# Access to Kubernetes configuration file

ID: analytics/access-to-kubernetes-configuration-file
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Sensitive File Access Analytics

A process accessed a Kubernetes node configuration file.

## Goal

Gain access to the Kubernetes environment.

## Response

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variation 1: Access to Kubernetes configuration file by an unusual process

Name: Access to Kubernetes configuration file by an unusual process
Severity: Low

## Variation 2: Access to Kubernetes configuration file in a suspicious Kubernetes context

Name: Access to Kubernetes configuration file in a suspicious Kubernetes context
Severity: Low
