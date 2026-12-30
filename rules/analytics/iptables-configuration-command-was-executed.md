# Iptables configuration command was executed

ID: analytics/iptables-configuration-command-was-executed
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify System Firewall (T1686)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent
Tags: Evasion Analytics

The iptables process was executed with a command to add, delete or flush rules on the host.

## Goal

Weaken or disable the host firewall by deleting rules or flushing entire rule tables, or redirect traffic through port forwarding to reach internal services or proxy command and control traffic.

## Response

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variation 1: An uncommon iptables flush of an entire firewall table

Name: An uncommon iptables flush of an entire firewall table
Severity: Low
Description: An uncommon iptables command was executed to flush an entire table without naming a chain.

## Variation 2: An uncommon iptables firewall rule flush

Name: An uncommon iptables firewall rule flush
Severity: Low
Description: An uncommon iptables command was executed to flush rules.

## Variation 3: An uncommon iptables port forwarding rule

Name: An uncommon iptables port forwarding rule
Severity: Low
Description: An uncommon iptables command was executed to perform port forwarding.
MITRE: Disable or Modify System Firewall (T1686), Proxy: Internal Proxy (T1090.001)
Tactics: Defense Impairment (TA0112), Command and Control (TA0011)

## Variation 4: An uncommon iptables firewall rule deletion

Name: An uncommon iptables firewall rule deletion
Severity: Low
Description: An uncommon iptables command was executed to delete a rule.

## Variation 5: An iptables port forwarding rule uncommon on the host was executed

Name: An iptables port forwarding rule uncommon on the host was executed
Description: An iptables command was executed to perform port forwarding. This command is uncommon for the host.
MITRE: Disable or Modify System Firewall (T1686), Proxy: Internal Proxy (T1090.001)
Tactics: Defense Impairment (TA0112), Command and Control (TA0011)

## Variation 6: An uncommon iptables firewall rule deletion on the host

Name: An uncommon iptables firewall rule deletion on the host
Description: An iptables command was executed to delete a rule. This command is uncommon for the host and unpopular in the organization.

## Variation 7: An uncommon iptables firewall rule flush on the host

Name: An uncommon iptables firewall rule flush on the host
Description: An iptables command was executed to flush rules. This command is uncommon for the host.
