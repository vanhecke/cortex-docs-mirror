# Potential denial of wallet abusing AI services

ID: analytics/potential-denial-of-wallet-abusing-ai-services
Severity: Low
Type: analytics
MITRE: Endpoint Denial of Service: Application Exhaustion Flood (T1499.003), Resource Hijacking (T1496)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

An ML model experienced a sudden spike in requests in a short time. MITRE ATLAS Techniques: AML.T0029 - Denial of ML Service, AML.T0034 - Cost Harvesting. OWASP Top 10 LLM Technique: LLM10 - Unbounded Consumption.

## Goal

Disrupting or shutting down an ML service.

## Response

Investigate the impact on the ML service.

## Variation 1: Possible denial of wallet abusing AI services

Name: Possible denial of wallet abusing AI services
Severity: Medium
