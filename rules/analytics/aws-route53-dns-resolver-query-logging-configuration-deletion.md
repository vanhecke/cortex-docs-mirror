# AWS Route53 DNS Resolver query logging configuration deletion

ID: analytics/aws-route53-dns-resolver-query-logging-configuration-deletion
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

An AWS identity has deleted Route53 DNS Resolver query logging configuration.

## Goal

Evade detection while performing DNS traffic or tunneling.

## Response

Check if there were any network attempts that fit the deleted rule. Check The cloud identity activity prior/after to the configuration deletion.

## Variation 1: Successful AWS Route53 DNS Resolver query logging configuration deletion by a non-admin identity

Name: Successful AWS Route53 DNS Resolver query logging configuration deletion by a non-admin identity
Severity: Medium
