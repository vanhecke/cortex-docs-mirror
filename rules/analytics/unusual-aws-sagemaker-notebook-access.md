# Unusual AWS SageMaker notebook access
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Cloud API (T1059.009)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-aws-sagemaker-notebook-access

## Description

A cloud identity accessed an AWS SageMaker notebook for the first time. MITRE ATLAS Technique: AML.T0008 - Acquire Infrastructure: AI Development Workspaces.

## Attacker's goals

Gain access to AI/ML resources and services.

## Investigative actions

Examine which AWS SageMaker notebooks were accessed. Investigate any unusual activity originating from the suspected identity.
