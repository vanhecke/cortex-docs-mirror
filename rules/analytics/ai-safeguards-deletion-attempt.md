# AI safeguards deletion attempt
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log; Azure Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/ai-safeguards-deletion-attempt

## Description

A cloud identity deleted AI safeguards. MITRE ATLAS Technique: AML.T0015 - Evade ML Model.

## Attacker's goals

Evade model's restrictions and potentially accessing sensitive data or banned topics.

## Investigative actions

Examine which AI models were affected. Investigate any unusual activity originating from the suspected identity.

## Variations (fields that differ from the rule above)

### AI safeguards were successfully deleted
Sev: Low
