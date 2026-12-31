# An internal Cloud resource performed port scan on external networks
Sev: Medium
Tactic: Discovery (TA0007); Impact (TA0040)
Tech: Network Service Discovery (T1046); Resource Hijacking (T1496); Cloud Service Discovery (T1526)
ReqData: XDR Agent
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-internal-cloud-resource-performed-port-scan-on-external-networks

## Description

An internal cloud resource attempted to connect to the same destination port of multiple external IP addresses. This may be a result of the cloud resource being hijacked by an attacker. Attackers perform port scans on a specific destination port for reconnaissance purposes, to detect known vulnerable services that accept connections in the specific port, and perform targeted attacks against them.

## Attacker's goals

Detect vulnerable services, which listen on known ports and are opened to the Internet.

## Investigative actions

Check if similar activity was performed on additional cloud resources. Check if similar activity was performed against additional ports and external ip addresses from the same cloud resource. Check which process triggered the port scanning activity and for what purpose.
