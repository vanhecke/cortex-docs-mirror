# Unusual Process Spawned by Nginx in Ingress-Nginx pod

ID: analytics/unusual-process-spawned-by-nginx-in-ingress-nginx-pod
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Exploit Public-Facing Application (T1190)
Tactics: Execution (TA0002), Initial Access (TA0001)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Unusual Process Spawned by Nginx in Ingress-Nginx pod.

## Goal

An attacker attempts to use nginx for lateral movement or privilege escalation.

## Response

Investigate the child processes for malicious activity and network connections to an external host.

## Variation 1: Unusual process spawned by ingress-nginx with a critical-severity vulnerability found the workload

Name: Unusual process spawned by ingress-nginx with a critical-severity vulnerability found the workload
Severity: High
