# Unusual AWS user added to group

ID: analytics/unusual-aws-user-added-to-group
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

AWS user added to AWS group, possibly to elevate privileges and gain more access to resources.

## Goal

Gain persistence and elevate privileges.

## Response

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variation 1: Unusual AWS user added to group from a Kubernetes Pod

Name: Unusual AWS user added to group from a Kubernetes Pod
