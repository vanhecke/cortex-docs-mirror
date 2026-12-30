# Uncommon SSH session was established

ID: analytics/uncommon-ssh-session-was-established
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071), Non-Standard Port (T1571)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls
Tags: NDR Lateral Movement Analytics

An uncommon SSH session was established.

## Goal

Attackers may use SSH or any similar utility to create a network tunnel to allow an attacker to covertly connect to an internal host.

## Response

Review the external IP/domain using known intelligence tools. Investigate the causality of the process and its user ID to find uncommon behaviors. Search for processes or files that were created by this SSH instance.

## Variation 1: An Uncommon SSH session was established using a rare server HASSH for the ssh server

Name: An Uncommon SSH session was established using a rare server HASSH for the ssh server
Description: An Uncommon SSH session was established using a rare server HASSH for the ssh server.

## Variation 2: An Uncommon SSH session was established using a rare client HASSH for the agent

Name: An Uncommon SSH session was established using a rare client HASSH for the agent
Description: An uncommon SSH session was established using a rare client HASSH for the agent.

## Variation 3: An Uncommon SSH session was established using a rare request banner for the agent

Name: An Uncommon SSH session was established using a rare request banner for the agent
Description: An Uncommon SSH session was established using a rare request banner for the agent.

## Variation 4: An Uncommon SSH session was established using a rare Response banner for the ssh server

Name: An Uncommon SSH session was established using a rare Response banner for the ssh server
Description: An Uncommon SSH session was established using a rare Response banner for the ssh server.

## Variation 5: An Uncommon SSH session was established using a rare Response banner

Name: An Uncommon SSH session was established using a rare Response banner
Description: An Uncommon SSH session was established using a rare Response banner.

## Variation 6: An Uncommon SSH session was established using a rare request banner

Name: An Uncommon SSH session was established using a rare request banner
Description: An Uncommon SSH session was established using a rare request banner.

## Variation 7: An Uncommon SSH session was established using a rare Client HASSH

Name: An Uncommon SSH session was established using a rare Client HASSH
Description: An uncommon SSH session was established using a rare client HASSH.

## Variation 8: An Uncommon SSH session was established using a rare Server HASSH

Name: An Uncommon SSH session was established using a rare Server HASSH
Description: An Uncommon SSH session was established using a rare Server HASSH.

## Variation 9: A suspicious SSH session was established

Name: A suspicious SSH session was established
Description: A suspicious SSH session was established to a globally rare external IP using a nonstandard SSH port.

## Variation 10: An Uncommon SSH session was established to a rare IP address

Name: An Uncommon SSH session was established to a rare IP address
Description: An uncommon SSH session was established to a rare remote IP address.

## Variation 11: An Uncommon SSH session was established using a nonstandard SSH port

Name: An Uncommon SSH session was established using a nonstandard SSH port
Description: An uncommon SSH session was established with a destination port using a nonstandard SSH port.

## Variation 12: Uncommon SSH session was established to a rare internal IP

Name: Uncommon SSH session was established to a rare internal IP
Description: An uncommon SSH session was established to a rare internal IP.

## Variation 13: Uncommon SSH session was established that involved a higher than usual volume

Name: Uncommon SSH session was established that involved a higher than usual volume
Description: Uncommon SSH session was established that involved a higher than usual volume.

## Variation 14: Uncommon SSH session was established to an internal IP

Name: Uncommon SSH session was established to an internal IP
Severity: Informational
Description: An uncommon SSH session was established to an internal IP.
