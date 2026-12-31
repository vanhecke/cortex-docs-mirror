# Uncommon driver loaded
Sev: Low
Tactic: Stealth (TA0005)
Tech: Rootkit (T1014)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-driver-loaded

## Description

An uncommon driver was loaded which may be an attempt to terminate the EDR or install rootkit.

## Attacker's goals

Install a rootkit to gain kernel-level to gain full control over the machine or disable security products.

## Investigative actions

Investigate which process created the driver or how it has been loaded.

## Variations (fields that differ from the rule above)

### Known malicious driver loaded
Sev: High

**Description:**
Known malicious driver loaded.

### Uncommon driver loaded by a Web server process
Sev: High

**Description:**
An uncommon driver was loaded which may be an attempt to terminate the EDR or install rootkit by a Web server process.

### Uncommon and known vulnerable driver loaded
Sev: Medium

**Description:**
Uncommon and known vulnerable driver loaded.

### Globally rare and unsigned driver loaded from a non-standard path
Sev: High

**Description:**
Globally rare and unsigned driver loaded from a non-standard path.

### Globally rare and unsigned driver loaded
Sev: Medium

**Description:**
Globally rare and unsigned driver loaded.

### Uncommon driver with a globally rare vendor loaded as a service
Sev: Medium

### Uncommon driver loaded from a non-standard path
Sev: Medium

**Description:**
An uncommon driver was loaded which may be an attempt to terminate the EDR or install rootkit from a non-standard path.

### Uncommon driver loaded with test signing mode enabled

**Description:**
An uncommon driver was loaded on an endpoint running in test signing mode which may be an attempt to terminate the EDR or install rootkit.
