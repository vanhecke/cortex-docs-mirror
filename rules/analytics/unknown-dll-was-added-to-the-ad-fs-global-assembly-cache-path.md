# Unknown DLL was added to the AD FS Global Assembly Cache path
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process (T1556)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Federation Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unknown-dll-was-added-to-the-ad-fs-global-assembly-cache-path

## Description

A new and unknown DLL was created within the Active Directory Federation Services (AD FS) Global Assembly Cache (GAC). Attackers may manipulate IdentityServer adapters to achieve persistence or execute malicious code within the AD FS environment.

## Attacker's goals

Attackers may inject malicious code into the AD FS server and manipulate the IdentityServer adapters to gain persistence.

## Investigative actions

Check if the AD FS service was stopped or restarted around the time of modification. Identify the user or process responsible for the file creation. Verify if the DLL is digitally signed by Microsoft. Compare the modification timestamp of this DLL against others in the same directory.

## Variations (fields that differ from the rule above)

### Suspicious DLL was added to the AD FS Global Assembly Cache path
Sev: Low
