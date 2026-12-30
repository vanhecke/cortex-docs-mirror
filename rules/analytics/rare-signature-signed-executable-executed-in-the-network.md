# Rare signature signed executable executed in the network

ID: analytics/rare-signature-signed-executable-executed-in-the-network
Severity: Informational
Type: analytics_bioc
MITRE: Subvert Trust Controls: Code Signing (T1553.002)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent

Attackers may use signed executables by less known vendors to bypass security features.

## Goal

Adversaries may use signed binaries to bypass security features.

## Response

Check if this is legitimate software installed by a legitimate user and intentionally.

## Variation 1: Rare signature signed forensic tool remotely executed in the network

Name: Rare signature signed forensic tool remotely executed in the network
Severity: Medium
Response: Check if this is legitimate software installed by a legitimate user and intentionally. Check the capabilities of the forensic tool, for example if it can read data directly from the disk. Check other activities seen from the same remote IP address.

## Variation 2: Rare signature signed forensic tool executed in the network

Name: Rare signature signed forensic tool executed in the network
Severity: Low
Response: Check if this is legitimate software installed by a legitimate user and intentionally. Check the capabilities of the forensic tool, for example if it can read data directly from the disk.

## Variation 3: Rare signature signed executable extracted from an internet-downloaded archive and executed in the network

Name: Rare signature signed executable extracted from an internet-downloaded archive and executed in the network
Severity: Low

## Variation 4: Rare signature signed executable downloaded from an uncommon source and executed in the network

Name: Rare signature signed executable downloaded from an uncommon source and executed in the network
Severity: Low
