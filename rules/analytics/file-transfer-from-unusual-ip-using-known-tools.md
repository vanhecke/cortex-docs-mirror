# File transfer from unusual IP using known tools

ID: analytics/file-transfer-from-unusual-ip-using-known-tools
Severity: Informational
Type: analytics_bioc
MITRE: Ingress Tool Transfer (T1105)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

An adversary might use known tools to transfer tools/payloads into the compromised machine.

## Goal

Expand attack vectors and compromise the rest of the network.

## Response

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variation 1: File transfer from unusual IP using known tools in a Kubernetes pod

Name: File transfer from unusual IP using known tools in a Kubernetes pod
Severity: Low
