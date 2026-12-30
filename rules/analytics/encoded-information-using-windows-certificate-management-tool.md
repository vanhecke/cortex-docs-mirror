# Encoded information using Windows certificate management tool

ID: analytics/encoded-information-using-windows-certificate-management-tool
Severity: Medium
Type: analytics_bioc
MITRE: Obfuscated Files or Information: Encrypted/Encoded File (T1027.013), Deobfuscate/Decode Files or Information (T1140)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Encoding/decoding to/from using certutil.exe could be used to evade detection.

## Goal

Evade detection by executing processes with obfuscated arguments.

## Response

Check encoded/decoded command content and see whether it is benign or malicious.

## Variation 1: Encoded information using Windows certificate management tool by an AI agent

Name: Encoded information using Windows certificate management tool by an AI agent
