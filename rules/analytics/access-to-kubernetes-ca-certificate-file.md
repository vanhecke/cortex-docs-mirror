# Access to Kubernetes CA certificate file

ID: analytics/access-to-kubernetes-ca-certificate-file
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics

A process accessed a Kubernetes CA certificate file.

## Goal

Make API calls against the Kubernetes cluster.

## Response

Look for additional suspicious activities. Verify if the exposed certificate was used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed certificate.

## Variation 1: Access to Kubernetes CA certificate file by an unusual process

Name: Access to Kubernetes CA certificate file by an unusual process
Severity: Low
Description: A process accessed a Kubernetes CA certificate file for the first time.
