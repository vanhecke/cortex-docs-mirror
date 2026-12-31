# Potential denial of wallet abusing AI services
Sev: Low
Tactic: Impact (TA0040)
Tech: Endpoint Denial of Service: Application Exhaustion Flood (T1499.003); Resource Hijacking (T1496)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/potential-denial-of-wallet-abusing-ai-services

## Description

An ML model experienced a sudden spike in requests in a short time. MITRE ATLAS Techniques: AML.T0029 - Denial of ML Service, AML.T0034 - Cost Harvesting. OWASP Top 10 LLM Technique: LLM10 - Unbounded Consumption.

## Attacker's goals

Disrupting or shutting down an ML service.

## Investigative actions

Investigate the impact on the ML service.

## Variations (fields that differ from the rule above)

### Possible denial of wallet abusing AI services
Sev: Medium
