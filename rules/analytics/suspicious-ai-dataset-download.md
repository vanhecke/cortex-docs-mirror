# Suspicious AI Dataset Download
Sev: Low
Tactic: Impact (TA0040)
Tech: Data Manipulation: Stored Data Manipulation (T1565.001)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-ai-dataset-download

## Description

A model dataset was accessed by an identity that typically doesn't interact with dataset files. MITRE ATLAS Technique: AML.T0035 - ML Artifact Collection.

## Attacker's goals

Manipulate datasets used by ML models.

## Investigative actions

Determine which dataset was accessed. Examine the changes made to the dataset.

## Variations (fields that differ from the rule above)

### Suspicious First-Time AI Dataset Download by Identity
Sev: Medium
