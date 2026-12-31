# Encoded information using Windows certificate management tool
Sev: Medium
Tactic: Stealth (TA0005)
Tech: Obfuscated Files or Information: Encrypted/Encoded File (T1027.013); Deobfuscate/Decode Files or Information (T1140)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/encoded-information-using-windows-certificate-management-tool

## Description

Encoding/decoding to/from using certutil.exe could be used to evade detection.

## Attacker's goals

Evade detection by executing processes with obfuscated arguments.

## Investigative actions

Check encoded/decoded command content and see whether it is benign or malicious.

## Variations (fields that differ from the rule above)

### Encoded information using Windows certificate management tool by an AI agent
