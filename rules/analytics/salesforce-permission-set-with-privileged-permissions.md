# Salesforce permission set with privileged permissions

ID: analytics/salesforce-permission-set-with-privileged-permissions
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001), Account Manipulation (T1098)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

A Salesforce permission set was modified or assigned with privileged permissions such as Modify All Data, View All Data, Manage Users, Customize Application, or Author Apex, affecting one or more users.

## Goal

An attacker is attempting to escalate privileges within Salesforce by adding privileged permissions such as Modify All Data, View All Data, Manage Users, Customize Application, or Author Apex to a permission set. These permissions can be used to exfiltrate data, take over accounts, deploy malicious code, or maintain persistent access.

## Response

Verify if the user responsible for the alert is authorized to assign these permissions the activity. Examine the user's actions preceding and following the activation of the alert. Review the specific permissions that were added and assess their risk. Check if the permission set is assigned to any users and identify who is affected. Analyze the actions carried out by the user responsible for granting the permissions.

## Variation 1: Salesforce permission set with privileged permissions with suspicious characteristics

Name: Salesforce permission set with privileged permissions with suspicious characteristics
Severity: Low
Description: A suspicious modification of a Salesforce permission set with privileged permissions was detected with anomalous characteristics.
