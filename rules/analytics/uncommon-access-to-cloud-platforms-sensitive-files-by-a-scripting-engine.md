# Uncommon access to cloud platforms' sensitive files by a scripting engine

ID: analytics/uncommon-access-to-cloud-platforms-sensitive-files-by-a-scripting-engine
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores (T1555)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A scripting engine has accessed sensitive cloud platforms' files.

## Goal

Gain access/control over internal cloud platforms or repositories.

## Response

Investigate if the behavior is known to the user or part of known product's procedure. Investigate if the actor processes command line contains malicious indicators or a script file.

## Variation 1: Uncommon access to cloud platforms' sensitive files using an uncommon script or utility by an AI agent

Name: Uncommon access to cloud platforms' sensitive files using an uncommon script or utility by an AI agent
Severity: Low

## Variation 2: Uncommon access to cloud platforms' sensitive files by an uncommon script or utility

Name: Uncommon access to cloud platforms' sensitive files by an uncommon script or utility
Severity: Low
