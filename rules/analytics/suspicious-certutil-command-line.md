# Suspicious certutil command line
Sev: Medium
Tactic: Command and Control (TA0011); Stealth (TA0005)
Tech: System Binary Proxy Execution (T1218); Ingress Tool Transfer (T1105)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-certutil-command-line

## Description

An attacker may use certutil to download malware.

## Attacker's goals

An attacker may use certutil to download malware.

## Investigative actions

Check whether the URL is benign and if this was a desired behavior as part of its normal execution flow. Check whether the downloaded file is malicious.

## Variations (fields that differ from the rule above)

### Suspicious certutil command line by an AI agent
