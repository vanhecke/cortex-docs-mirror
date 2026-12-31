# Uncommon reverse SSH tunnel to external domain/ip
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Protocol Tunneling (T1572)
ReqData: XDR Agent
Tags: Abnormal Communication Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-reverse-ssh-tunnel-to-external-domain-ip

## Description

An uncommon reverse SSH tunnel might have been created.

## Attacker's goals

Attackers may use SSH to create an encrypted tunnel to allow an attacker to covertly connect to an internal host.

## Investigative actions

Review the external ip/domain. Investigate the causality of the process.

## Variations (fields that differ from the rule above)

### Uncommon reverse SOCKS proxy SSH tunnel to external domain/ip
Sev: Medium

### Uncommon reverse SSH tunnel to external domain/ip to a sensitive port via a non-default bind port
Sev: Medium

### Uncommon reverse SSH tunnel to external domain/ip using a sensitive port
