# Suspicious DotNet log file created

ID: analytics/suspicious-dotnet-log-file-created
Severity: Low
Type: analytics_bioc
MITRE: Reflective Code Loading (T1620), Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Payloads that use the DotNet framework may generate suspicious Microsoft DotNet log files.

## Goal

Run/Inject DotNet code in the context of a signed process.

## Response

Verify if the actor process is using DotNet in a valid way.* Check if a new application was recently installed on the host at the time of the alert.

## Variation 1: DotNet log file created by svchost from 'Absolute software Corp' causality

Name: DotNet log file created by svchost from 'Absolute software Corp' causality
Severity: Informational
Description: Causality 'Absolute software Corp' loads/injects into svchost and creates DotNet log files.

## Variation 2: Suspicious DotNet log file created from an injected thread

Name: Suspicious DotNet log file created from an injected thread

## Variation 3: Suspicious DotNet log file created
