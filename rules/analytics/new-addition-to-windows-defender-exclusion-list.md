# New addition to Windows Defender exclusion list
Sev: Low
Tactic: Stealth (TA0005); Defense Impairment (TA0112)
Tech: Hide Artifacts: File/Path Exclusions (T1564.012); Disable or Modify Tools (T1685)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/new-addition-to-windows-defender-exclusion-list

## Description

Windows Defender keeps the exclusion list in the registry, and any addition to it will cause it to ignore a process, path or file extension.

## Attacker's goals

Gain code execution on the host and evade security controls.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the excluded object type (process, path or extension) and nature. Check if the excluded object is malicious.

## Variations (fields that differ from the rule above)

### New addition to Windows Defender exclusion list from an unsigned process
Sev: Medium
