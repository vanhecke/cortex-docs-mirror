# Mshta.exe launched with suspicious arguments

ID: analytics/mshta-exe-launched-with-suspicious-arguments
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Mshta (T1218.005)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Microsoft HTML application host process has been launched with suspicious arguments, which may indicate malicious intent.

## Goal

Gain code execution on the host and evade security controls.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
