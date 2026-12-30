# Stored credentials exported using credwiz.exe

ID: analytics/stored-credentials-exported-using-credwiz-exe
Severity: Low
Type: analytics_bioc
MITRE: Credentials from Password Stores (T1555)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Attackers may abuse the credwiz tool to export stored accounts.

## Goal

An attacker may attempt to gain higher privileges.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Stored credentials exported using credwiz.exe using keymgr.dll's KRShowKeyMgr function

Name: Stored credentials exported using credwiz.exe using keymgr.dll's KRShowKeyMgr function
Severity: Medium
Description: Attackers may abuse the credwiz tool to export stored accounts using keymgr.dll's KRShowKeyMgr function.

## Variation 2: Stored credentials exported using credwiz.exe over RDP

Name: Stored credentials exported using credwiz.exe over RDP
Description: Attackers may abuse the credwiz tool to export stored accounts over RDP.
MITRE: Credentials from Password Stores (T1555), Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Credential Access (TA0006), Lateral Movement (TA0008)

## Variation 3: Stored credentials exported using credwiz.exe with a built-in Windows tool

Name: Stored credentials exported using credwiz.exe with a built-in Windows tool
Description: Attackers may abuse the credwiz tool to export stored accounts with a built-in Windows tool.
