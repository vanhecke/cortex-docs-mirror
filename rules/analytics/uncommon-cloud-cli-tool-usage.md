# Uncommon cloud CLI tool usage
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Cloud API (T1059.009)
ReqData: XDR Agent
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/uncommon-cloud-cli-tool-usage

## Description

An uncommon execution of a cloud CLI tool.

## Attacker's goals

Abuse cloud APIs to execute malicious commands.

## Investigative actions

Check what cloud CLI commands were executed.* Verify which cloud resources may have been affected.

## Variations (fields that differ from the rule above)

### Uncommon cloud CLI tool usage within a web server pod
Sev: Low

### Uncommon cloud CLI tool usage within a web server
Sev: Low

### Uncommon cloud CLI tool usage within a cloud instance
Sev: Low

### Uncommon cloud CLI tool usage within a Kubernetes pod
