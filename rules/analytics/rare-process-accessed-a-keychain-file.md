# Rare process accessed a Keychain file
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores: Keychain (T1555.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Credentials Grabbing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-process-accessed-a-keychain-file

## Description

An unusual process accessed a Keychain file. This might indicate a credential-grabbing attempt.

## Attacker's goals

Obtain access to credentials stored in the Keychain file.

## Investigative actions

Determine whether it is legitimate for the process to access credential data directly. Analyze the process/application that touched the Keychain. Check for any other suspicious actions that were performed by the process. Look for unusual access to resources using credentials stored on said Keychain.

## Variations (fields that differ from the rule above)

### Rare process accessed a Keychain file using the networksetup tool
Sev: High
Tactic: Credential Access (TA0006); Reconnaissance (TA0043)
Tech: Credentials from Password Stores: Keychain (T1555.001); Gather Victim Host Information (T1592)

### Rare process accessed a Keychain file while installing a new certificate
Sev: Medium
Tactic: Credential Access (TA0006); Defense Impairment (TA0112)
Tech: Credentials from Password Stores: Keychain (T1555.001); Subvert Trust Controls: Install Root Certificate (T1553.004)

### Rare process accessed a Keychain file initiated by a causality actor with a rare path
Sev: Low

### Rare process accessed a Keychain file initiated by an unsigned causality actor
Sev: Low

### Rare unsigned process accessed a Keychain file, initiated by an AI agent
Sev: Low

### Rare unsigned process accessed a Keychain file
Sev: Low
