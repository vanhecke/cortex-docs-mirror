# Unusual AWS SageMaker notebook access

ID: analytics/unusual-aws-sagemaker-notebook-access
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Cloud API (T1059.009)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity accessed an AWS SageMaker notebook for the first time. MITRE ATLAS Technique: AML.T0008 - Acquire Infrastructure: AI Development Workspaces.

## Goal

Gain access to AI/ML resources and services.

## Response

Examine which AWS SageMaker notebooks were accessed. Investigate any unusual activity originating from the suspected identity.
