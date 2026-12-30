# Uncommon reverse SSH tunnel to external domain/ip

ID: analytics/uncommon-reverse-ssh-tunnel-to-external-domain-ip
Severity: Low
Type: analytics_bioc
MITRE: Protocol Tunneling (T1572)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: Abnormal Communication Analytics

An uncommon reverse SSH tunnel might have been created.

## Goal

Attackers may use SSH to create an encrypted tunnel to allow an attacker to covertly connect to an internal host.

## Response

Review the external ip/domain. Investigate the causality of the process.

## Variation 1: Uncommon reverse SOCKS proxy SSH tunnel to external domain/ip

Name: Uncommon reverse SOCKS proxy SSH tunnel to external domain/ip
Severity: Medium

## Variation 2: Uncommon reverse SSH tunnel to external domain/ip to a sensitive port via a non-default bind port

Name: Uncommon reverse SSH tunnel to external domain/ip to a sensitive port via a non-default bind port
Severity: Medium

## Variation 3: Uncommon reverse SSH tunnel to external domain/ip using a sensitive port

Name: Uncommon reverse SSH tunnel to external domain/ip using a sensitive port
