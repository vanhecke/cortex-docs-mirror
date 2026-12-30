# A user accessed an uncommon AppID

ID: analytics/a-user-accessed-an-uncommon-appid
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Web Service (T1567)
Tactics: Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall threat Logs, Palo Alto Networks Firewall traffic Logs, XDR Agent
Modules: Identity Threat Module

A user accessed an uncommon AppID that is rarely accessed by them or anyone else in the organization.

## Goal

A user accessed an uncommon AppID that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert.

## Variation 1: A user accessed an uncommon external peer-to-peer service

Name: A user accessed an uncommon external peer-to-peer service
Description: A user accessed an uncommon external peer-to-peer service that is rarely accessed by them or anyone else in the organization.
Goal: A user accessed an uncommon external peer-to-peer service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

## Variation 2: A user accessed an uncommon external file-sharing service

Name: A user accessed an uncommon external file-sharing service
Description: A user accessed an uncommon external file-sharing service that is rarely accessed by them or anyone else in the organization.
Goal: A user accessed an uncommon external file-sharing service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

## Variation 3: A user accessed an uncommon peer-to-peer service

Name: A user accessed an uncommon peer-to-peer service
Description: A user accessed an uncommon peer-to-peer service that is rarely accessed by them or anyone else in the organization.
Goal: A user accessed an uncommon peer-to-peer service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

## Variation 4: A user accessed an uncommon file-sharing service

Name: A user accessed an uncommon file-sharing service
Description: A user accessed an uncommon file-sharing service that is rarely accessed by them or anyone else in the organization.
Goal: A user accessed an uncommon file-sharing service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to exfiltrate sensitive data.

## Variation 5: A user accessed an uncommon VPN service

Name: A user accessed an uncommon VPN service
Description: A user connected to an unusual VPN service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to hide their online activity.
Goal: A user connected to an unusual VPN service that is rarely accessed by them or anyone else in the organization. This may indicate an attempt to hide their online activity.
