# Unusual AI model invocation
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Cloud API (T1059.009)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-ai-model-invocation

## Description

A cloud identity invoked an AI model for the first time. MITRE ATLAS Technique: AML.T0050 - Command and Scripting Interpreter.

## Attacker's goals

Gain access to AI models.

## Investigative actions

Examine which AI models were invoked. Investigate any unusual activity originating from the suspected identity.
