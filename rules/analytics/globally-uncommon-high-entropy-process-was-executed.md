# Globally uncommon high entropy process was executed

ID: analytics/globally-uncommon-high-entropy-process-was-executed
Severity: Informational
Type: analytics_bioc
MITRE: Obfuscated Files or Information (T1027)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

A process with high entropy and a globally uncommon hash was executed.

## Goal

Adversaries may attempt to make an executable difficult to discover or analyze by compressing, encrypting, encoding, or otherwise obfuscating its contents.

## Response

Check if the process' file is either compressed, encrypted, obfuscated or packed.

## Variation 1: Globally uncommon high entropy process was executed by an untrusted CGO

Name: Globally uncommon high entropy process was executed by an untrusted CGO
Severity: Low
Description: A process with high entropy and a globally uncommon hash was executed by an untrusted CGO.

## Variation 2: Globally uncommon high entropy process was executed by a web server process or CGO

Name: Globally uncommon high entropy process was executed by a web server process or CGO
Severity: Low
Description: A process with high entropy and a globally uncommon hash was executed by a web server process or CGO.
MITRE: Obfuscated Files or Information (T1027), External Remote Services (T1133), Server Software Component: Web Shell (T1505.003)
Tactics: Stealth (TA0005), Initial Access (TA0001), Persistence (TA0003)

## Variation 3: Globally uncommon high entropy process was extracted from an internet-downloaded archive and executed

Name: Globally uncommon high entropy process was extracted from an internet-downloaded archive and executed
Severity: Low
Description: A process with high entropy and a globally uncommon hash was extracted from an internet-downloaded archive and executed.

## Variation 4: Globally uncommon high entropy process was downloaded from an uncommon source and executed by an AI agent

Name: Globally uncommon high entropy process was downloaded from an uncommon source and executed by an AI agent
Severity: Low
Description: A process with high entropy and a globally uncommon hash was downloaded from an uncommon source and executed.

## Variation 5: Globally uncommon high entropy process was downloaded from an uncommon source and executed

Name: Globally uncommon high entropy process was downloaded from an uncommon source and executed
Severity: Low
Description: A process with high entropy and a globally uncommon hash was downloaded from an uncommon source and executed.
