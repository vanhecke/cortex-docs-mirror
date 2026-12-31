# AWS web ACL deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-web-acl-deletion

## Description

Web ACL defines a collection of rules to use to inspect and control web requests. A Web ACL has been deleted.

## Attacker's goals

To impair defense, this may assist data exfiltration.

## Investigative actions

Verify if the identity intended to delete the Web ACL. Check what resources are affected by the Web ACL deletion.

## Variations (fields that differ from the rule above)

### Successful AWS web ACL deletion by a non-admin identity
Sev: Low
