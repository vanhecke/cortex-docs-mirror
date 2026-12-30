# Rare process accessed a Keychain file

ID: analytics/rare-process-accessed-a-keychain-file
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores: Keychain (T1555.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics

An unusual process accessed a Keychain file. This might indicate a credential-grabbing attempt.

## Goal

Obtain access to credentials stored in the Keychain file.

## Response

Determine whether it is legitimate for the process to access credential data directly. Analyze the process/application that touched the Keychain. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials stored on said Keychain.

## Variation 1: Rare process accessed a Keychain file using the networksetup tool

Name: Rare process accessed a Keychain file using the networksetup tool
Severity: High
MITRE: Credentials from Password Stores: Keychain (T1555.001), Gather Victim Host Information (T1592)
Tactics: Credential Access (TA0006), Reconnaissance (TA0043)

## Variation 2: Rare process accessed a Keychain file while installing a new certificate

Name: Rare process accessed a Keychain file while installing a new certificate
Severity: Medium
MITRE: Credentials from Password Stores: Keychain (T1555.001), Subvert Trust Controls: Install Root Certificate (T1553.004)
Tactics: Credential Access (TA0006), Defense Impairment (TA0112)

## Variation 3: Rare process accessed a Keychain file initiated by a causality actor with a rare path

Name: Rare process accessed a Keychain file initiated by a causality actor with a rare path
Severity: Low

## Variation 4: Rare process accessed a Keychain file initiated by an unsigned causality actor

Name: Rare process accessed a Keychain file initiated by an unsigned causality actor
Severity: Low

## Variation 5: Rare unsigned process accessed a Keychain file, initiated by an AI agent

Name: Rare unsigned process accessed a Keychain file, initiated by an AI agent
Severity: Low

## Variation 6: Rare unsigned process accessed a Keychain file

Name: Rare unsigned process accessed a Keychain file
Severity: Low
