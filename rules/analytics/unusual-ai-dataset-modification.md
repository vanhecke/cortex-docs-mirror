# Unusual AI dataset modification

ID: analytics/unusual-ai-dataset-modification
Severity: Low
Type: analytics_bioc
MITRE: Data Manipulation: Stored Data Manipulation (T1565.001)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity modified an AI dataset. MITRE ATLAS Techniques: AML.T0059 - Erode Dataset Integrity, AML.T0018.000 - Backdoor ML Model: Poison ML Model. OWASP Top 10 LLM Technique: LLM04 - Data and Model Poisoning.

## Goal

Poison datasets used by ML models.

## Response

Examine changed datasets and determine which ML models were affected. Investigate any unusual activity originating from the suspected identity.

## Variation 1: Unusual AI dataset modification from an internal IP address

Name: Unusual AI dataset modification from an internal IP address
Severity: Informational
