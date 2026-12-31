# Cloud AI agent was modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-ai-agent-was-modified

## Description

A cloud identity modified AI agent. MITRE ATLAS Technique: AML.T0015 - Evade ML Model.

## Attacker's goals

Modify AI agents to evade certain restrictions and potentially access sensitive data.

## Investigative actions

Examine changed AI agent and determine how it was affected. Investigate any unusual activity originating from the suspected identity.

## Variations (fields that differ from the rule above)

### Unusual modification of AI agent
Sev: Low
