# Unusual Netsh PortProxy rule
Sev: Low
Tactic: Command and Control (TA0011); Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall (T1686); Proxy: Internal Proxy (T1090.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-netsh-portproxy-rule

## Description

Attackers may use Netsh PortProxy rules as part of malicious actions performed in an organizational network (e.g., for tunneling).

## Attacker's goals

Adding or deleting netsh forwarding rules as a proxy and to avoid possible detection.

## Investigative actions

Check the connect address and if it's a known IP/domain. Check whether the causality group owner (CGO) process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Unusual Netsh PortProxy rule by non-netsh process
Sev: Medium

### Unusual Netsh PortProxy rule by an unsigned causality actor
Sev: Medium
