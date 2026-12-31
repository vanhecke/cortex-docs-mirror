# Suspicious container runtime connection from within a Kubernetes Pod
Sev: Informational
Tactic: Execution (TA0002)
Tech: Container Administration Command (T1609); Deploy Container (T1610)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers, Container Runtime Socket Abuse Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-container-runtime-connection-from-within-a-kubernetes-pod

## Description

A process from within a Kubernetes Pod communicated with the container runtime daemon using the runtime socket. This may indicate an adversary attempting to escape from the Kubernetes Pod to the host.

## Attacker's goals

Escape from a container to the host machine and expand the foothold in the network.

## Investigative actions

Change the container socket configuration. Check if the default Docker daemon binding to TCP changed. If so, non-root users may gain access to the container.

## Variations (fields that differ from the rule above)

### Suspicious container runtime connection from within a Kubernetes Pod using the curl client
Sev: Low

### Suspicious container runtime connection from within a Kubernetes Pod using the docker client
Sev: Medium
