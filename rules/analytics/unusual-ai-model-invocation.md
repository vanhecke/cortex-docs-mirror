# Unusual AI model invocation

ID: analytics/unusual-ai-model-invocation
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Cloud API (T1059.009)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity invoked an AI model for the first time. MITRE ATLAS Technique: AML.T0050 - Command and Scripting Interpreter.

## Goal

Gain access to AI models.

## Response

Examine which AI models were invoked. Investigate any unusual activity originating from the suspected identity.
