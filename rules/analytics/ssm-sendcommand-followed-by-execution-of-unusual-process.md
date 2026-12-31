# SSM SendCommand followed by execution of unusual process
Sev: Medium
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services: Direct Cloud VM Connections (T1021.008); Command and Scripting Interpreter (T1059)
ReqData: AWS Audit Log; XDR Agent
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/ssm-sendcommand-followed-by-execution-of-unusual-process

## Description

An AWS SSM SendCommand was issued followed by the execution of an unusual process on the target EC2 instance.

## Attacker's goals

Execute unauthorized commands on a cloud instance by leveraging AWS Systems Manager.

## Investigative actions

Identify the SSM document that was executed and review its contents. Examine the unusual process that was spawned on the target instance. Validate the identity that issued the SendCommand and check for signs of compromise.
