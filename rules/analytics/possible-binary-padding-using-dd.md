# Possible binary padding using dd
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Obfuscated Files or Information: Binary Padding (T1027.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/possible-binary-padding-using-dd

## Description

A suspicious dd command ran and added data to a binary. This may indicate binary padding to change the hash of a file.

## Attacker's goals

An adversary may use binary padding to avoid hash-based blacklists and static antivirus signatures.

## Investigative actions

Check the padded file and try to understand the impact of padding this specific binary.
