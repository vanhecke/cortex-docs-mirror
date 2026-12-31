# Suspicious access to cloud credential files
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Cloud
Tags: Cloud Lateral Movement Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-access-to-cloud-credential-files

## Description

A process accessed multiple cloud credential files, which may indicate a credential theft activity.

## Attacker's goals

Gain initial access to the cloud environment.

## Investigative actions

Verify if the executing process is doing more suspicious activities. Verify if the exposed credential files were used to access to the cloud environment. Verify which operations were used against the cloud environment with the exposed credentials.

## Variations (fields that differ from the rule above)

### Suspicious access to Amazon SSM Hybrid Activation credential files
Sev: Medium

### Suspicious access to cloud credential files of various cloud providers within a cloud instance
Sev: Low

### Suspicious access to cloud credential files within a cloud instance

### Suspicious access to Windows cloud credential files of various cloud providers
Sev: Medium

### Suspicious access to Windows cloud credential files by an unusual process
Sev: Low

### Suspicious access to cloud credential files of various cloud providers
Sev: Medium

### Suspicious access to cloud credential files by an unusual process
Sev: Low
