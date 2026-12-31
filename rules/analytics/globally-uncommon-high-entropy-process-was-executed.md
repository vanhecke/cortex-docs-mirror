# Globally uncommon high entropy process was executed
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Obfuscated Files or Information (T1027)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-high-entropy-process-was-executed

## Description

A process with high entropy and a globally uncommon hash was executed.

## Attacker's goals

Adversaries may attempt to make an executable difficult to discover or analyze by compressing, encrypting, encoding, or otherwise obfuscating its contents.

## Investigative actions

Check if the process' file is either compressed, encrypted, obfuscated or packed.

## Variations (fields that differ from the rule above)

### Globally uncommon high entropy process was executed by an untrusted CGO
Sev: Low

**Description:**
A process with high entropy and a globally uncommon hash was executed by an untrusted CGO.

### Globally uncommon high entropy process was executed by a web server process or CGO
Sev: Low
Tactic: Stealth (TA0005); Initial Access (TA0001); Persistence (TA0003)
Tech: Obfuscated Files or Information (T1027); External Remote Services (T1133); Server Software Component: Web Shell (T1505.003)

**Description:**
A process with high entropy and a globally uncommon hash was executed by a web server process or CGO.

### Globally uncommon high entropy process was extracted from an internet-downloaded archive and executed
Sev: Low

**Description:**
A process with high entropy and a globally uncommon hash was extracted from an internet-downloaded archive and executed.

### Globally uncommon high entropy process was downloaded from an uncommon source and executed by an AI agent
Sev: Low

**Description:**
A process with high entropy and a globally uncommon hash was downloaded from an uncommon source and executed.

### Globally uncommon high entropy process was downloaded from an uncommon source and executed
Sev: Low

**Description:**
A process with high entropy and a globally uncommon hash was downloaded from an uncommon source and executed.
