# Untrusted process contacted LLM API
Sev: Informational
Tactic: Resource Development (TA0042)
Tech: Obtain Capabilities: Artificial Intelligence (T1588.007)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/untrusted-process-contacted-llm-api

## Description

An untrusted process contacted an LLM API.

## Attacker's goals

Adversaries may use LLM APIs to create malicious payload dynamically. Each payload will be slightly different making detection more complex.

## Investigative actions

Investigate the process that contacted the LLM API. Check if this LLM API access is legitimate and expected. Analyze the data potentially sent to the LLM service.

## Variations (fields that differ from the rule above)

### Untrusted process contacted a rare LLM API
Sev: Low

**Description:**
An untrusted process contacted a rare LLM API.
