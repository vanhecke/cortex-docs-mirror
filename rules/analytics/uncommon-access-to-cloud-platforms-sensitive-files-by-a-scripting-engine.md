# Uncommon access to cloud platforms' sensitive files by a scripting engine
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores (T1555)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-access-to-cloud-platforms-sensitive-files-by-a-scripting-engine

## Description

A scripting engine has accessed sensitive cloud platforms' files.

## Attacker's goals

Gain access/control over internal cloud platforms or repositories.

## Investigative actions

Investigate if the behavior is known to the user or part of known product's procedure. Investigate if the actor processes command line contains malicious indicators or a script file.

## Variations (fields that differ from the rule above)

### Uncommon access to cloud platforms' sensitive files using an uncommon script or utility by an AI agent
Sev: Low

### Uncommon access to cloud platforms' sensitive files by an uncommon script or utility
Sev: Low
