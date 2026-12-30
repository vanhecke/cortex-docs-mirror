# Suspicious ML Model Download

ID: analytics/suspicious-ml-model-download
Severity: Low
Type: analytics_bioc
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A model artifact was accessed from cloud storage by an identity that typically doesn't interact with model files. MITRE ATLAS Technique: AML.T0035 - ML Artifact Collection.

## Goal

Adversaries may collect ML artifacts for exfiltration or for use in ML Attack Staging.

## Response

Examine the bucket to determine which model was accessed. Verify that this command was executed by a trusted source.

## Variation 1: Suspicious First-Time AI Model Download by Identity

Name: Suspicious First-Time AI Model Download by Identity
Severity: Medium
Description: A model artifact was accessed from cloud storage by an identity that did not interact with model files recently.
