# Unusual process executed by AWS Systems Manager

ID: analytics/unusual-process-executed-by-aws-systems-manager
Severity: Medium
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Modules: Cloud
Tags: SSM Remote Management Analytics

An unusual process was executed by the AWS Systems Manager agent. Adversaries may use the Systems Manager agent to execute malicious commands on an endpoint.

## Goal

Adversaries may execute malicious code using legitimate cloud administration tools.

## Response

Verify if this is a legitimate script or command being run by an administrator using AWS Systems Manager.
