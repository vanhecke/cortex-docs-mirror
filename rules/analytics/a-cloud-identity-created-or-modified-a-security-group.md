# A cloud identity created or modified a security group
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-cloud-identity-created-or-modified-a-security-group

## Description

A cloud identity created or modified a security group.

## Attacker's goals

Bypass network security controls to gain access to restricted cloud resources.

## Investigative actions

Check which security rules were added or modified. Check whether the identity that modified the security group rules is permitted to perform such action. Check which cloud resources can be affected by the security group.

## Variations (fields that differ from the rule above)

### A cloud identity opened a security group to the Internet
Sev: Medium

**Description:**
A cloud identity modified a security group to allow network access from the Internet.

### A cloud identity opened a security group to an unknown IP
Sev: Low

**Description:**
A cloud identity modified a security group to allow network access from an unknown IP.
