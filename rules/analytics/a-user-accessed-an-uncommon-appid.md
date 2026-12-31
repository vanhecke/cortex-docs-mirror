# A user accessed an uncommon AppID
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Web Service (T1567)
ReqData: Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall threat Logs; Palo Alto Networks Firewall traffic Logs; XDR Agent
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-accessed-an-uncommon-appid

## Description

A user accessed an uncommon AppID that is rarely accessed by them or anyone else in the organization.

## Attacker's goals

A user accessed an uncommon AppID that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

## Investigative actions

Check for any other suspicious activity related to the host and the user involved in the alert.

## Variations (fields that differ from the rule above)

### A user accessed an uncommon external peer-to-peer service

**Description:**
A user accessed an uncommon external peer-to-peer service that is rarely accessed by them or anyone else in the organization.

**Attacker's goals:**
A user accessed an uncommon external peer-to-peer service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

### A user accessed an uncommon external file-sharing service

**Description:**
A user accessed an uncommon external file-sharing service that is rarely accessed by them or anyone else in the organization.

**Attacker's goals:**
A user accessed an uncommon external file-sharing service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

### A user accessed an uncommon peer-to-peer service

**Description:**
A user accessed an uncommon peer-to-peer service that is rarely accessed by them or anyone else in the organization.

**Attacker's goals:**
A user accessed an uncommon peer-to-peer service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

### A user accessed an uncommon file-sharing service

**Description:**
A user accessed an uncommon file-sharing service that is rarely accessed by them or anyone else in the organization.

**Attacker's goals:**
A user accessed an uncommon file-sharing service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

### A user accessed an uncommon VPN service

**Description:**
A user connected to an unusual VPN service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to hide their online activity.

**Attacker's goals:**
A user connected to an unusual VPN service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to hide their online activity.
