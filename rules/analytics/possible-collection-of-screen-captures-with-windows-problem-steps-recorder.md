# Possible collection of screen captures with Windows Problem Steps Recorder
Sev: Medium
Tactic: Collection (TA0009)
Tech: Screen Capture (T1113)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-collection-of-screen-captures-with-windows-problem-steps-recorder

## Description

Windows Problem Steps Recorder (psr.exe), can record screen and clicks. Adversaries may abuse psr.exe to create screen captures and collect them afterward.

## Attacker's goals

Evading security controls and collecting screen captures of the desktop.

## Investigative actions

Monitor the command-line arguments of psr.exe and the process causality. Validate the following criteria, if none of them are correct, follow incident response procedures: Check the causality of execution and if the TSS script was executed (Microsoft Troubleshooting Script). If output parameters in the command line are executed by the user. If the parent process is known in the organization as a support tool.
