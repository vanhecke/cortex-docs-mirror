# Suspicious access to cloud credential files

ID: analytics/suspicious-access-to-cloud-credential-files
Severity: Informational
Type: analytics
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Cloud
Tags: Cloud Lateral Movement Analytics

A process accessed multiple cloud credential files, which may indicate a credential theft activity.

## Goal

Gain initial access to the cloud environment.

## Response

Verify if the executing process is doing more suspicious activities. Verify if the exposed credential files were used to access to the cloud environment. Verify which operations were used against the cloud environment with the exposed credentials.

## Variation 1: Suspicious access to Amazon SSM Hybrid Activation credential files

Name: Suspicious access to Amazon SSM Hybrid Activation credential files
Severity: Medium

## Variation 2: Suspicious access to cloud credential files of various cloud providers within a cloud instance

Name: Suspicious access to cloud credential files of various cloud providers within a cloud instance
Severity: Low

## Variation 3: Suspicious access to cloud credential files within a cloud instance

Name: Suspicious access to cloud credential files within a cloud instance

## Variation 4: Suspicious access to Windows cloud credential files of various cloud providers

Name: Suspicious access to Windows cloud credential files of various cloud providers
Severity: Medium

## Variation 5: Suspicious access to Windows cloud credential files by an unusual process

Name: Suspicious access to Windows cloud credential files by an unusual process
Severity: Low

## Variation 6: Suspicious access to cloud credential files of various cloud providers

Name: Suspicious access to cloud credential files of various cloud providers
Severity: Medium

## Variation 7: Suspicious access to cloud credential files by an unusual process

Name: Suspicious access to cloud credential files by an unusual process
Severity: Low
