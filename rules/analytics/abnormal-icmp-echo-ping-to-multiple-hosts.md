# Abnormal ICMP echo (PING) to multiple hosts

ID: analytics/abnormal-icmp-echo-ping-to-multiple-hosts
Severity: Low
Type: analytics
MITRE: Remote System Discovery (T1018)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

An endpoint performed an abnormal ICMP echo (PING) to multiple hosts on the network.

## Goal

An adversary may use the ICMP protocol to map IP addresses, hostnames and segments to plan its lateral movement over the network.

## Response

Verify if the host is a newly deployed host. Verify if newly services or applications that require network mapping were installed on the initiating host.
