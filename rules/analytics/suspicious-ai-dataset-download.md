# Suspicious AI Dataset Download

ID: analytics/suspicious-ai-dataset-download
Severity: Low
Type: analytics_bioc
MITRE: Data Manipulation: Stored Data Manipulation (T1565.001)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A model dataset was accessed by an identity that typically doesn't interact with dataset files. MITRE ATLAS Technique: AML.T0035 - ML Artifact Collection.

## Goal

Manipulate datasets used by ML models.

## Response

Determine which dataset was accessed. Examine the changes made to the dataset.

## Variation 1: Suspicious First-Time AI Dataset Download by Identity

Name: Suspicious First-Time AI Dataset Download by Identity
Severity: Medium
