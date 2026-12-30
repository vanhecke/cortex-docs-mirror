# AI model discovery

ID: analytics/ai-model-discovery
Severity: Low
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity listed available AI models. This behavior often suggests reconnaissance on AI models and potential misuse. MITRE ATLAS Technique: AML.T0007 - Discover ML Artifacts.

## Goal

Gather information about AI models in the environment.

## Response

Determine which AI models were enumerated. Monitor the usage of affected AI models to detect potential misuse, such as unusual or excessive access attempts. Investigate any unusual activity originating from the suspected identity.
