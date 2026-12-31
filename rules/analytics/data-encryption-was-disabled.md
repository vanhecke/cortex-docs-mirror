# Data encryption was disabled
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Weaken Encryption (T1600); Disable or Modify Tools (T1685)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/data-encryption-was-disabled

## Description

A cloud identity has disabled data encryption.

## Attacker's goals

An attacker is trying to access sensitive data in plaintext. An attacker might try to exfiltrate plaintext data to an endpoint controlled by the attacker and avoid detection. An attacker can re-encrypt the data with a key that is available only to the attacker.

## Investigative actions

Check if the identity intended to disable data encryption. Check which cloud assets were affected by manipulating the above-mentioned configuration file. Check if the identity performed additional suspicious actions to affected assets.
