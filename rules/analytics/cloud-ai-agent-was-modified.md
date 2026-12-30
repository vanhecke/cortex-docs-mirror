# Cloud AI agent was modified

ID: analytics/cloud-ai-agent-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity modified AI agent. MITRE ATLAS Technique: AML.T0015 - Evade ML Model.

## Goal

Modify AI agents to evade certain restrictions and potentially access sensitive data.

## Response

Examine changed AI agent and determine how it was affected. Investigate any unusual activity originating from the suspected identity.

## Variation 1: Unusual modification of AI agent

Name: Unusual modification of AI agent
Severity: Low
