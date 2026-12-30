# Pod Escape Using Log Mounts

ID: analytics/pod-escape-using-log-mounts
Severity: Medium
Type: analytics_bioc
MITRE: Escape to Host (T1611)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT

A process inside a Kubernetes pod created a symbolic link inside a directory tailed by node log collectors, indicating a potential container escape via the logging pipeline.

## Goal

Exfiltrate sensitive host files through the trusted node logging pipeline, without generating outbound traffic from the attacker pod.

## Response

Verify whether the symlink target is sensitive (secrets, credentials, kubeconfig, other pods' SA tokens). Check whether a node log-collector DaemonSet on this node shipped the file downstream. Review the pod's bind-mounts and privilege posture (hostPath, privileged, capabilities).

## Variation 1: Pod Escape Using Log Mounts with risky Kubernetes context

Name: Pod Escape Using Log Mounts with risky Kubernetes context
Severity: Low
