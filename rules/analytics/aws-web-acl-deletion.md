# AWS web ACL deletion

ID: analytics/aws-web-acl-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

Web ACL defines a collection of rules to use to inspect and control web requests. A Web ACL has been deleted.

## Goal

To impair defense, this may assist data exfiltration.

## Response

Verify if the identity intended to delete the Web ACL. Check what resources are affected by the Web ACL deletion.

## Variation 1: Successful AWS web ACL deletion by a non-admin identity

Name: Successful AWS web ACL deletion by a non-admin identity
Severity: Low
