# Suspicious DotNet log file created
Sev: Low
Tactic: Stealth (TA0005)
Tech: Reflective Code Loading (T1620); Process Injection (T1055)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-dotnet-log-file-created

## Description

Payloads that use the DotNet framework may generate suspicious Microsoft DotNet log files.

## Attacker's goals

Run/Inject DotNet code in the context of a signed process.

## Investigative actions

Verify if the actor process is using DotNet in a valid way.* Check if a new application was recently installed on the host at the time of the alert.

## Variations (fields that differ from the rule above)

### DotNet log file created by svchost from 'Absolute software Corp' causality
Sev: Informational

**Description:**
Causality 'Absolute software Corp' loads/injects into svchost and creates DotNet log files.

### Suspicious DotNet log file created from an injected thread

### Suspicious DotNet log file created
