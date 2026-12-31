# Pod Escape Using Log Mounts
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Escape to Host (T1611)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/pod-escape-using-log-mounts

## Description

A process inside a Kubernetes pod created a symbolic link inside a directory tailed by node log collectors, indicating a potential container escape via the logging pipeline.

## Attacker's goals

Exfiltrate sensitive host files through the trusted node logging pipeline, without generating outbound traffic from the attacker pod.

## Investigative actions

Verify whether the symlink target is sensitive (secrets, credentials, kubeconfig, other pods' SA tokens). Check whether a node log-collector DaemonSet on this node shipped the file downstream. Review the pod's bind-mounts and privilege posture (hostPath, privileged, capabilities).

## Variations (fields that differ from the rule above)

### Pod Escape Using Log Mounts with risky Kubernetes context
Sev: Low
