# Port Sweep
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Network Service Discovery (T1046)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/port-sweep

## Description

The endpoint connected, or attempted to connect, to multiple hosts using privileged ports that serve a well-defined function. Attackers perform port sweep for reconnaissance purposes, to find computers or servers that accept connections on these ports, and to find vulnerable services that can be exploited. Coverage for port sweeps using data arriving solely from Cortex agents is incomplete.

## Attacker's goals

An attacker is determining which ports are open or closed on remote endpoints in an attempt to identify the endpoint operating system, firewall configuration, and exploitable services.

## Investigative actions

Ensure that the source of the port sweep is not a new server in the network. New domain controllers or servers hosting services such as SNMP can cause false positives. Check for new known vulnerabilities in the ports scanned, this method is often used to target known vulnerabilities.

## Variations (fields that differ from the rule above)

### Port Sweep to multiple subnets
Sev: Low
