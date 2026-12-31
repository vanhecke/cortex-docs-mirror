# Abnormal ICMP echo (PING) to multiple hosts
Sev: Low
Tactic: Discovery (TA0007)
Tech: Remote System Discovery (T1018)
ReqData: XDR Agent
ActP: 14 Days
TestP: 5 Hours
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/abnormal-icmp-echo-ping-to-multiple-hosts

## Description

An endpoint performed an abnormal ICMP echo (PING) to multiple hosts on the network.

## Attacker's goals

An adversary may use the ICMP protocol to map IP addresses, hostnames and segments to plan its lateral movement over the network.

## Investigative actions

Verify if the host is a newly deployed host. Verify if newly services or applications that require network mapping were installed on the initiating host.
