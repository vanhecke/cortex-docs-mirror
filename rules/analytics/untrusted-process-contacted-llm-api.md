# Untrusted process contacted LLM API

ID: analytics/untrusted-process-contacted-llm-api
Severity: Informational
Type: analytics_bioc
MITRE: Obtain Capabilities: Artificial Intelligence (T1588.007)
Tactics: Resource Development (TA0042)
Data sources: XDR Agent

An untrusted process contacted an LLM API.

## Goal

Adversaries may use LLM APIs to create malicious payload dynamically. Each payload will be slightly different making detection more complex.

## Response

Investigate the process that contacted the LLM API. Check if this LLM API access is legitimate and expected. Analyze the data potentially sent to the LLM service.

## Variation 1: Untrusted process contacted a rare LLM API

Name: Untrusted process contacted a rare LLM API
Severity: Low
Description: An untrusted process contacted a rare LLM API.
