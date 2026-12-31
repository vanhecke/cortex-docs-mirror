# File transfer from unusual IP using known tools
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Ingress Tool Transfer (T1105)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/file-transfer-from-unusual-ip-using-known-tools

## Description

An adversary might use known tools to transfer tools/payloads into the compromised machine.

## Attacker's goals

Expand attack vectors and compromise the rest of the network.

## Investigative actions

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variations (fields that differ from the rule above)

### File transfer from unusual IP using known tools in a Kubernetes pod
Sev: Low
