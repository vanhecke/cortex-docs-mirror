# Unusual process accessed a crypto wallet's files

ID: analytics/unusual-process-accessed-a-crypto-wallet-s-files
Severity: Low
Type: analytics_bioc
MITRE: Data from Local System (T1005)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics

An unusual process has accessed files belonging to a cryptocurrency wallet.

## Goal

Obtain access to cryptocurrency stored in the wallet.

## Response

Determine whether it is legitimate for the process to access such files. Analyze the process/application that accessed the file. Check for any other suspicious actions that were performed by the process. Audit the usage of the cryptocurrency stored in the wallet.
