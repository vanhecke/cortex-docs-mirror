# Unusual process accessed a crypto wallet's files
Sev: Low
Tactic: Collection (TA0009)
Tech: Data from Local System (T1005)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-a-crypto-wallet-s-files

## Description

An unusual process has accessed files belonging to a cryptocurrency wallet.

## Attacker's goals

Obtain access to cryptocurrency stored in the wallet.

## Investigative actions

Determine whether it is legitimate for the process to access such files. Analyze the process/application that accessed the file. Check for any other suspicious actions that were performed by the process. Audit the usage of the cryptocurrency stored in the wallet.
