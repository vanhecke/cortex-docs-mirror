# Suspicious container runtime connection from within a Kubernetes Pod

ID: analytics/suspicious-container-runtime-connection-from-within-a-kubernetes-pod
Severity: Informational
Type: analytics_bioc
MITRE: Container Administration Command (T1609), Deploy Container (T1610)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers, Container Runtime Socket Abuse Analytics

A process from within a Kubernetes Pod communicated with the container runtime daemon using the runtime socket. This may indicate an adversary attempting to escape from the Kubernetes Pod to the host.

## Goal

Escape from a container to the host machine and expand the foothold in the network.

## Response

Change the container socket configuration. Check if the default Docker daemon binding to TCP changed. If so, non-root users may gain access to the container.

## Variation 1: Suspicious container runtime connection from within a Kubernetes Pod using the curl client

Name: Suspicious container runtime connection from within a Kubernetes Pod using the curl client
Severity: Low

## Variation 2: Suspicious container runtime connection from within a Kubernetes Pod using the docker client

Name: Suspicious container runtime connection from within a Kubernetes Pod using the docker client
Severity: Medium
