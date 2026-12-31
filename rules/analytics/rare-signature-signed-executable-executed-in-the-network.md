# Rare signature signed executable executed in the network
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Subvert Trust Controls: Code Signing (T1553.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/rare-signature-signed-executable-executed-in-the-network

## Description

Attackers may use signed executables by less known vendors to bypass security features.

## Attacker's goals

Adversaries may use signed binaries to bypass security features.

## Investigative actions

Check if this is legitimate software installed by a legitimate user and intentionally.

## Variations (fields that differ from the rule above)

### Rare signature signed forensic tool remotely executed in the network
Sev: Medium

**Investigative actions:**
Check if this is legitimate software installed by a legitimate user and intentionally. Check the capabilities of the forensic tool, for example if it can read data directly from the disk. Check other activities seen from the same remote IP address.

### Rare signature signed forensic tool executed in the network
Sev: Low

**Investigative actions:**
Check if this is legitimate software installed by a legitimate user and intentionally. Check the capabilities of the forensic tool, for example if it can read data directly from the disk.

### Rare signature signed executable extracted from an internet-downloaded archive and executed in the network
Sev: Low

### Rare signature signed executable downloaded from an uncommon source and executed in the network
Sev: Low
