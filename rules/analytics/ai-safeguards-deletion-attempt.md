# AI safeguards deletion attempt

ID: analytics/ai-safeguards-deletion-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity deleted AI safeguards. MITRE ATLAS Technique: AML.T0015 - Evade ML Model.

## Goal

Evade model's restrictions and potentially accessing sensitive data or banned topics.

## Response

Examine which AI models were affected. Investigate any unusual activity originating from the suspected identity.

## Variation 1: AI safeguards were successfully deleted

Name: AI safeguards were successfully deleted
Severity: Low
