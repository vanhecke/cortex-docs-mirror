# Stored credentials exported using credwiz.exe
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores (T1555)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/stored-credentials-exported-using-credwiz-exe

## Description

Attackers may abuse the credwiz tool to export stored accounts.

## Attacker's goals

An attacker may attempt to gain higher privileges.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### Stored credentials exported using credwiz.exe using keymgr.dll's KRShowKeyMgr function
Sev: Medium

**Description:**
Attackers may abuse the credwiz tool to export stored accounts using keymgr.dll's KRShowKeyMgr function.

### Stored credentials exported using credwiz.exe over RDP
Tactic: Credential Access (TA0006); Lateral Movement (TA0008)
Tech: Credentials from Password Stores (T1555); Remote Services: Remote Desktop Protocol (T1021.001)

**Description:**
Attackers may abuse the credwiz tool to export stored accounts over RDP.

### Stored credentials exported using credwiz.exe with a built-in Windows tool

**Description:**
Attackers may abuse the credwiz tool to export stored accounts with a built-in Windows tool.
