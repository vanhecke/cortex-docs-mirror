# Tampering with Internet Explorer Protected Mode configuration
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/tampering-with-internet-explorer-protected-mode-configuration

## Description

When an add-on is running inside Protected Mode attempts to launch a broker process (or any other program), the ElevationPolicy Registry key is checked to determine how the process should be launched. Internet Explorer will run a broker process with higher rights that can use the current user's permissions to take actions that would otherwise be prohibited when rendering content inside the Protected Mode sandbox. https://blogs.msdn.microsoft.com/ieinternals/2009/11/30/understanding-the-protected-mode-elevation-dialog/.

## Attacker's goals

When an add-on is running inside Protected Mode attempts to launch a broker process, this key is checked to determine how the process should be launched. Attackers may change this value to make the process launch with higher privileges.

## Investigative actions

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Tampering with Internet Explorer Protected Mode default configuration
Sev: Medium

### Tampering with Internet Explorer Protected Mode specific app configuration
