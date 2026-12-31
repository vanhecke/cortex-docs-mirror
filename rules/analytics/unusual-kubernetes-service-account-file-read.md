# Unusual Kubernetes service account file read
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/unusual-kubernetes-service-account-file-read

## Description

An unusual process opened a Kubernetes service account file for the first time.

## Attacker's goals

Utilize the Kubernetes service account files to perform additional actions on the cluster.

## Investigative actions

Check the exposed Kubernetes service account usage in the cluster. Check if any other suspicious activity was performed inside the pod.

## Variations (fields that differ from the rule above)

### Unusual Kubernetes service account file read within a new pod

### Kubernetes service account file read

### Suspicious Kubernetes service account file read from the projected volume path
Sev: Medium

### Suspicious Kubernetes service account token read via an interactive shell
Sev: Medium

### Suspicious Kubernetes service account token read by an unusual process
Sev: Low

**Description:**
An unusual process opened the Kubernetes service account token file for the first time.

### Suspicious Kubernetes service account file read by an unusual process
Sev: Low

### Suspicious Kubernetes service account token read
Sev: Low

**Description:**
An unusual process opened the Kubernetes service account token file for the first time.
