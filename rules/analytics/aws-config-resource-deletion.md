# AWS config resource deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-config-resource-deletion

## Description

An AWS config resource deletion this includes: Config rule, organization rule, configuration recorder, remediation configuration, conformance pack, configuration aggregator, delivery channel, retention configuration.

## Attacker's goals

An attacker may modify Config configuration to evade detection.

## Investigative actions

Check why the identity deleted the configuration. Check what resources are relevant to the deleted config.
