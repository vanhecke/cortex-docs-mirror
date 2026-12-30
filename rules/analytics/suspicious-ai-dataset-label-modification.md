# Suspicious AI Dataset Label Modification

ID: analytics/suspicious-ai-dataset-label-modification
Severity: Low
Type: analytics_bioc
MITRE: Data Manipulation: Stored Data Manipulation (T1565.001)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

AI Dataset labels were modified by an identity that typically doesn't interact with labels. MITRE ATLAS Technique: AML.T0020 - Poison Training Data. OWASP Top 10 LLM Technique: LLM04 - Data and Model Poisoning.

## Goal

Contaminating training set, so that predictions on new data will be modified.

## Response

Check the identity that modified the dataset's labels. Check that the dataset is correctly labeled.
