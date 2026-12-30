# AI safeguards were modified

ID: analytics/ai-safeguards-were-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity modified AI safeguards. MITRE ATLAS Technique: AML.T0015 - Evade ML Model.

## Goal

Evade model's restrictions and potentially accessing sensitive data or banned topics.

## Response

Examine changed safeguards filters and determine which AI models were affected. Investigate any unusual activity originating from the suspected identity.

## Variation 1: Unusual modification of AI safeguards

Name: Unusual modification of AI safeguards
Severity: Low

## Variation 2: AI safeguards were created or modified

Name: AI safeguards were created or modified
Description: A cloud identity created or modified AI safeguards.
