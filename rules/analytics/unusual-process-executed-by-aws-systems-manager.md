# Unusual process executed by AWS Systems Manager
Sev: Medium
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059)
ReqData: XDR Agent
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-executed-by-aws-systems-manager

## Description

An unusual process was executed by the AWS Systems Manager agent. Adversaries may use the Systems Manager agent to execute malicious commands on an endpoint.

## Attacker's goals

Adversaries may execute malicious code using legitimate cloud administration tools.

## Investigative actions

Verify if this is a legitimate script or command being run by an administrator using AWS Systems Manager.
