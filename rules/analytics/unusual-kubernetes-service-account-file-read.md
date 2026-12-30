# Unusual Kubernetes service account file read

ID: analytics/unusual-kubernetes-service-account-file-read
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics, Non-Human Identity Analytics

An unusual process opened a Kubernetes service account file for the first time.

## Goal

Utilize the Kubernetes service account files to perform additional actions on the cluster.

## Response

Check the exposed Kubernetes service account usage in the cluster. Check if any other suspicious activity was performed inside the pod.

## Variation 1: Unusual Kubernetes service account file read within a new pod

Name: Unusual Kubernetes service account file read within a new pod

## Variation 2: Kubernetes service account file read

Name: Kubernetes service account file read

## Variation 3: Suspicious Kubernetes service account file read from the projected volume path

Name: Suspicious Kubernetes service account file read from the projected volume path
Severity: Medium

## Variation 4: Suspicious Kubernetes service account token read via an interactive shell

Name: Suspicious Kubernetes service account token read via an interactive shell
Severity: Medium

## Variation 5: Suspicious Kubernetes service account token read by an unusual process

Name: Suspicious Kubernetes service account token read by an unusual process
Severity: Low
Description: An unusual process opened the Kubernetes service account token file for the first time.

## Variation 6: Suspicious Kubernetes service account file read by an unusual process

Name: Suspicious Kubernetes service account file read by an unusual process
Severity: Low

## Variation 7: Suspicious Kubernetes service account token read

Name: Suspicious Kubernetes service account token read
Severity: Low
Description: An unusual process opened the Kubernetes service account token file for the first time.
