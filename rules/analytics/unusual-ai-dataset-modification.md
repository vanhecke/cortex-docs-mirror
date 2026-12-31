# Unusual AI dataset modification
Sev: Low
Tactic: Impact (TA0040)
Tech: Data Manipulation: Stored Data Manipulation (T1565.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-ai-dataset-modification

## Description

A cloud identity modified an AI dataset. MITRE ATLAS Techniques: AML.T0059 - Erode Dataset Integrity, AML.T0018.000 - Backdoor ML Model: Poison ML Model. OWASP Top 10 LLM Technique: LLM04 - Data and Model Poisoning.

## Attacker's goals

Poison datasets used by ML models.

## Investigative actions

Examine changed datasets and determine which ML models were affected. Investigate any unusual activity originating from the suspected identity.

## Variations (fields that differ from the rule above)

### Unusual AI dataset modification from an internal IP address
Sev: Informational
