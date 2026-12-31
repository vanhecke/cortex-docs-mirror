# Uncommon RMM Process Execution
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Remote Access Tools (T1219)
ReqData: XDR Agent
Tags: EDR RMM Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-rmm-process-execution

## Description

An uncommon Remote Monitoring and Management (RMM) product was observed running on the endpoint. This RMM tool has not been widely seen across the organization.

## Attacker's goals

Accessing a remote machine with full interactive graphic interface capabilities.

## Investigative actions

Check if the RMM product usage is approved in the organization. Ask the owners of the machine if they knowingly used this software. Investigate why the software was being used. Check if it was executed remotely or locally.

## Variations (fields that differ from the rule above)

### Uncommon RMM Process Execution downloaded from a low-reputation source
Sev: High

**Description:**
An uncommon Remote Monitoring and Management (RMM) product was downloaded from a rarely-seen internet source on a low-reputation top-level domain and executed on the endpoint. This RMM tool has not been widely seen across the organization.

### Uncommon RMM Process Execution with a control server on a low-reputation domain
Sev: Medium

**Description:**
An uncommon Remote Monitoring and Management (RMM) product was observed running on the endpoint with a command line specifying a control or relay server on a low-reputation top-level domain. This RMM tool has not been widely seen across the organization.

### Uncommon RMM Process Execution masquerading as a trusted process
Sev: Medium

**Description:**
An uncommon Remote Monitoring and Management (RMM) product was observed running on the endpoint under a file name that impersonates a trusted operating-system or application binary. This RMM tool has not been widely seen across the organization.

### Uncommon RMM Process Execution downloaded from a rarely-seen source
Sev: Low

**Description:**
An uncommon Remote Monitoring and Management (RMM) product was downloaded from an internet source that is rarely seen both in the organization and across tenants, and executed on the endpoint. This RMM tool has not been widely seen across the organization.

### Uncommon RMM Process Execution renamed from its original file name
Sev: Low

**Description:**
An uncommon Remote Monitoring and Management (RMM) product was observed running on the endpoint under a file name that differs from the original name embedded in the binary, in a renaming pattern that is rarely seen across tenants. This RMM tool has not been widely seen across the organization.

### Uncommon RMM Process Execution with a rarely-seen control server
Sev: Low

**Description:**
An uncommon Remote Monitoring and Management (RMM) product was observed running on the endpoint with a command line specifying a control or relay server that is rarely seen in the organization. This RMM tool has not been widely seen across the organization.

### Uncommon RMM Process Execution launched by a scripting engine

**Description:**
An uncommon Remote Monitoring and Management (RMM) product was launched by a scripting engine such as PowerShell, WScript or CScript, and was not started by its own vendor's management agent. This RMM tool has not been widely seen across the organization.
