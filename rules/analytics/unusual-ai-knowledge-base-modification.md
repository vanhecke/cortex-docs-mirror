# Unusual AI Knowledge Base Modification
Sev: Low
Tactic: Impact (TA0040)
Tech: Data Manipulation: Stored Data Manipulation (T1565.001)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-ai-knowledge-base-modification

## Description

An AI knowledge base was modified by an identity that typically doesn't interact with knowledge bases. MITRE ATLAS Technique: AML.T0070 - RAG Poisoning. OWASP Top 10 LLM Technique: LLM04 - Data and Model Poisoning.

## Attacker's goals

Contaminating knowledge base, so that contextual information will be incorrect, biased or harmful.

## Investigative actions

Check the identity that modified the knowledge base. Check recent additions to the knowledge base.

## Variations (fields that differ from the rule above)

### Suspicious AI Knowledge Base Modification
Sev: Medium

**Description:**
An AI knowledge base was modified by an identity that typically doesn't interact with knowledge bases, adding a new data source type.
