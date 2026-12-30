# SSM SendCommand followed by execution of unusual process

ID: analytics/ssm-sendcommand-followed-by-execution-of-unusual-process
Severity: Medium
Type: analytics
MITRE: Remote Services: Direct Cloud VM Connections (T1021.008), Command and Scripting Interpreter (T1059)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: AWS Audit Log, XDR Agent
Modules: Cloud
Tags: SSM Remote Management Analytics

An AWS SSM SendCommand was issued followed by the execution of an unusual process on the target EC2 instance.

## Goal

Execute unauthorized commands on a cloud instance by leveraging AWS Systems Manager.

## Response

Identify the SSM document that was executed and review its contents. Examine the unusual process that was spawned on the target instance. Validate the identity that issued the SendCommand and check for signs of compromise.
