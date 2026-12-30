# Unusual AI Knowledge Base Modification

ID: analytics/unusual-ai-knowledge-base-modification
Severity: Low
Type: analytics_bioc
MITRE: Data Manipulation: Stored Data Manipulation (T1565.001)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

An AI knowledge base was modified by an identity that typically doesn't interact with knowledge bases. MITRE ATLAS Technique: AML.T0070 - RAG Poisoning. OWASP Top 10 LLM Technique: LLM04 - Data and Model Poisoning.

## Goal

Contaminating knowledge base, so that contextual information will be incorrect, biased or harmful.

## Response

Check the identity that modified the knowledge base. Check recent additions to the knowledge base.

## Variation 1: Suspicious AI Knowledge Base Modification

Name: Suspicious AI Knowledge Base Modification
Severity: Medium
Description: An AI knowledge base was modified by an identity that typically doesn't interact with knowledge bases, adding a new data source type.
