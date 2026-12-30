# Unusual Netsh PortProxy rule

ID: analytics/unusual-netsh-portproxy-rule
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify System Firewall (T1686), Proxy: Internal Proxy (T1090.001)
Tactics: Command and Control (TA0011), Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LOLBIN Execution Analytics

Attackers may use Netsh PortProxy rules as part of malicious actions performed in an organizational network (e.g., for tunneling).

## Goal

Adding or deleting netsh forwarding rules as a proxy and to avoid possible detection.

## Response

Check the connect address and if it's a known IP/domain. Check whether the causality group owner (CGO) process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Unusual Netsh PortProxy rule by non-netsh process

Name: Unusual Netsh PortProxy rule by non-netsh process
Severity: Medium

## Variation 2: Unusual Netsh PortProxy rule by an unsigned causality actor

Name: Unusual Netsh PortProxy rule by an unsigned causality actor
Severity: Medium
