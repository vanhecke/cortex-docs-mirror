# Iptables configuration command was executed
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall (T1686)
ReqData: XDR Agent
Tags: Evasion Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iptables-configuration-command-was-executed

## Description

The iptables process was executed with a command to add, delete or flush rules on the host.

## Attacker's goals

Weaken or disable the host firewall by deleting rules or flushing entire rule tables, or redirect traffic through port forwarding to reach internal services or proxy command and control traffic.

## Investigative actions

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### An uncommon iptables flush of an entire firewall table
Sev: Low

**Description:**
An uncommon iptables command was executed to flush an entire table without naming a chain.

### An uncommon iptables firewall rule flush
Sev: Low

**Description:**
An uncommon iptables command was executed to flush rules.

### An uncommon iptables port forwarding rule
Sev: Low
Tactic: Defense Impairment (TA0112); Command and Control (TA0011)
Tech: Disable or Modify System Firewall (T1686); Proxy: Internal Proxy (T1090.001)

**Description:**
An uncommon iptables command was executed to perform port forwarding.

### An uncommon iptables firewall rule deletion
Sev: Low

**Description:**
An uncommon iptables command was executed to delete a rule.

### An iptables port forwarding rule uncommon on the host was executed
Tactic: Defense Impairment (TA0112); Command and Control (TA0011)
Tech: Disable or Modify System Firewall (T1686); Proxy: Internal Proxy (T1090.001)

**Description:**
An iptables command was executed to perform port forwarding. This command is uncommon for the host.

### An uncommon iptables firewall rule deletion on the host

**Description:**
An iptables command was executed to delete a rule. This command is uncommon for the host and unpopular in the organization.

### An uncommon iptables firewall rule flush on the host

**Description:**
An iptables command was executed to flush rules. This command is uncommon for the host.
