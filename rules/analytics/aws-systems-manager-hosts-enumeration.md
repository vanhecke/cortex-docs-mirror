# AWS Systems Manager hosts enumeration
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-systems-manager-hosts-enumeration

## Description

A cloud identity enumerated hosts managed by AWS Systems Manager. Adversaries may use this API to discover SSM managed instances as a precursor to lateral movement or remote code execution.

## Attacker's goals

Discover SSM managed instances to plan lateral movement, remote command execution, or further reconnaissance.

## Investigative actions

Determine whether the identity legitimately needs to enumerate SSM managed instances. Review subsequent activity by the identity, especially SSM SendCommand, StartSession, or instance profile modifications. Validate the source IP and user-agent of the API call.

## Variations (fields that differ from the rule above)

### AWS Systems Manager hosts enumeration via programmatic access
Sev: Low
