# AI safeguards were modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: AWS Audit Log; Azure Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/ai-safeguards-were-modified

## Description

A cloud identity modified AI safeguards. MITRE ATLAS Technique: AML.T0015 - Evade ML Model.

## Attacker's goals

Evade model's restrictions and potentially accessing sensitive data or banned topics.

## Investigative actions

Examine changed safeguards filters and determine which AI models were affected. Investigate any unusual activity originating from the suspected identity.

## Variations (fields that differ from the rule above)

### Unusual modification of AI safeguards
Sev: Low

### AI safeguards were created or modified

**Description:**
A cloud identity created or modified AI safeguards.
