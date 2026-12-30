# Possible code downloading from a remote host by Regsvr32

ID: analytics/possible-code-downloading-from-a-remote-host-by-regsvr32
Severity: Medium
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Regsvr32 (T1218.010)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Regsvr32 may be used to fetch arbitrary code from a remote host and execute it without dropping the payload onto the disk. Known to be used for malicious purposes.

## Goal

Gain code execution on the host and evade security controls.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
