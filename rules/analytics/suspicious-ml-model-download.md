# Suspicious ML Model Download
Sev: Low
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-ml-model-download

## Description

A model artifact was accessed from cloud storage by an identity that typically doesn't interact with model files. MITRE ATLAS Technique: AML.T0035 - ML Artifact Collection.

## Attacker's goals

Adversaries may collect ML artifacts for exfiltration or for use in ML Attack Staging.

## Investigative actions

Examine the bucket to determine which model was accessed. Verify that this command was executed by a trusted source.

## Variations (fields that differ from the rule above)

### Suspicious First-Time AI Model Download by Identity
Sev: Medium

**Description:**
A model artifact was accessed from cloud storage by an identity that did not interact with model files recently.
