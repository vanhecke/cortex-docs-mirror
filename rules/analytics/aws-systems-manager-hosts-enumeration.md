# AWS Systems Manager hosts enumeration

ID: analytics/aws-systems-manager-hosts-enumeration
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Infrastructure Discovery (T1580)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud
Tags: SSM Remote Management Analytics

A cloud identity enumerated hosts managed by AWS Systems Manager. Adversaries may use this API to discover SSM managed instances as a precursor to lateral movement or remote code execution.

## Goal

Discover SSM managed instances to plan lateral movement, remote command execution, or further reconnaissance.

## Response

Determine whether the identity legitimately needs to enumerate SSM managed instances. Review subsequent activity by the identity, especially SSM SendCommand, StartSession, or instance profile modifications. Validate the source IP and user-agent of the API call.

## Variation 1: AWS Systems Manager hosts enumeration via programmatic access

Name: AWS Systems Manager hosts enumeration via programmatic access
Severity: Low
