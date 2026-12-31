# AWS Route53 DNS Resolver query logging configuration deletion
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-route53-dns-resolver-query-logging-configuration-deletion

## Description

An AWS identity has deleted Route53 DNS Resolver query logging configuration.

## Attacker's goals

Evade detection while performing DNS traffic or tunneling.

## Investigative actions

Check if there were any network attempts that fit the deleted rule. Check The cloud identity activity prior/after to the configuration deletion.

## Variations (fields that differ from the rule above)

### Successful AWS Route53 DNS Resolver query logging configuration deletion by a non-admin identity
Sev: Medium
