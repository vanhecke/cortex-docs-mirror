# Unknown DLL was added to the AD FS Global Assembly Cache path

ID: analytics/unknown-dll-was-added-to-the-ad-fs-global-assembly-cache-path
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Federation Services Analytics

A new and unknown DLL was created within the Active Directory Federation Services (AD FS) Global Assembly Cache (GAC). Attackers may manipulate IdentityServer adapters to achieve persistence or execute malicious code within the AD FS environment.

## Goal

Attackers may inject malicious code into the AD FS server and manipulate the IdentityServer adapters to gain persistence.

## Response

Check if the AD FS service was stopped or restarted around the time of modification. Identify the user or process responsible for the file creation. Verify if the DLL is digitally signed by Microsoft. Compare the modification timestamp of this DLL against others in the same directory.

## Variation 1: Suspicious DLL was added to the AD FS Global Assembly Cache path

Name: Suspicious DLL was added to the AD FS Global Assembly Cache path
Severity: Low
