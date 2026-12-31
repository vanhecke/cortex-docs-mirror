# Suspicious AI Dataset Label Modification
Sev: Low
Tactic: Impact (TA0040)
Tech: Data Manipulation: Stored Data Manipulation (T1565.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-ai-dataset-label-modification

## Description

AI Dataset labels were modified by an identity that typically doesn't interact with labels. MITRE ATLAS Technique: AML.T0020 - Poison Training Data. OWASP Top 10 LLM Technique: LLM04 - Data and Model Poisoning.

## Attacker's goals

Contaminating training set, so that predictions on new data will be modified.

## Investigative actions

Check the identity that modified the dataset's labels. Check that the dataset is correctly labeled.
