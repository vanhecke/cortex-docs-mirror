# Potential kubelet impersonation attempt

ID: analytics/potential-kubelet-impersonation-attempt
Severity: Low
Type: analytics
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics

A process accessed both the Kubelet credentials and the Kubernetes CA certificate, indicating an attempt to impersonate the node agent and communicate with the API server.

## Goal

Impersonate the node agent to gain control over the cluster.

## Response

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variation 1: Potential kubelet impersonation attempt by an unusual process

Name: Potential kubelet impersonation attempt by an unusual process
Severity: Medium
