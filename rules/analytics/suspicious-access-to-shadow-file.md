# Suspicious access to shadow file

ID: analytics/suspicious-access-to-shadow-file
Severity: Informational
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers

An unpopular process accessed the shadow file.

## Goal

Attackers may attempt to dump the contents of these sensitive files to perform offline password cracking.

## Response

Check the process for more suspicious activity. Check whether this was a legitimate action.

## Variation 1: Suspicious access to shadow file in a Kubernetes Pod using a known text editor

Name: Suspicious access to shadow file in a Kubernetes Pod using a known text editor
Severity: Medium
Description: An unpopular process accessed the shadow file in a Kubernetes Pod.

## Variation 2: Suspicious access to shadow file using a known text editor

Name: Suspicious access to shadow file using a known text editor
Severity: Medium

## Variation 3: Suspicious access to shadow file in a Kubernetes Pod

Name: Suspicious access to shadow file in a Kubernetes Pod
Severity: Low

## Variation 4: Suspicious access to shadow file

Severity: Low
