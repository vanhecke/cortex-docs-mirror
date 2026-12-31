# Unusual AWS user added to group
Sev: Low
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-aws-user-added-to-group

## Description

AWS user added to AWS group, possibly to elevate privileges and gain more access to resources.

## Attacker's goals

Gain persistence and elevate privileges.

## Investigative actions

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variations (fields that differ from the rule above)

### Unusual AWS user added to group from a Kubernetes Pod
