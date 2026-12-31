# Potential kubelet impersonation attempt
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/potential-kubelet-impersonation-attempt

## Description

A process accessed both the Kubelet credentials and the Kubernetes CA certificate, indicating an attempt to impersonate the node agent and communicate with the API server.

## Attacker's goals

Impersonate the node agent to gain control over the cluster.

## Investigative actions

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variations (fields that differ from the rule above)

### Potential kubelet impersonation attempt by an unusual process
Sev: Medium
