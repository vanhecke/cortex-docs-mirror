# Unusual Process Spawned by Nginx in Ingress-Nginx pod
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001)
Tech: Command and Scripting Interpreter (T1059); Exploit Public-Facing Application (T1190)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-spawned-by-nginx-in-ingress-nginx-pod

## Description

Unusual Process Spawned by Nginx in Ingress-Nginx pod.

## Attacker's goals

An attacker attempts to use nginx for lateral movement or privilege escalation.

## Investigative actions

Investigate the child processes for malicious activity and network connections to an external host.

## Variations (fields that differ from the rule above)

### Unusual process spawned by ingress-nginx with a critical-severity vulnerability found the workload
Sev: High
