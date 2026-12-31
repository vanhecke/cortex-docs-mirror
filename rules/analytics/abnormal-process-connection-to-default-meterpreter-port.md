# Abnormal process connection to default Meterpreter port
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Non-Standard Port (T1571)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/abnormal-process-connection-to-default-meterpreter-port

## Description

This process has probably been compromised by Meterpreter and is now used by it to run malicious commands.

## Attacker's goals

Run Metasploits's malicious post-exploitation tool named Meterpreter to further compromise the host.

## Investigative actions

Verify if the destination IP is running a Metasploit server. Look for malicious action being done by the suspicious process.

## Variations (fields that differ from the rule above)

### Abnormal process connection to default Meterpreter port on an internet-facing server
Sev: Low
