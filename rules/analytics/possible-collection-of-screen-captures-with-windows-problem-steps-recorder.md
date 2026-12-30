# Possible collection of screen captures with Windows Problem Steps Recorder

ID: analytics/possible-collection-of-screen-captures-with-windows-problem-steps-recorder
Severity: Medium
Type: analytics_bioc
MITRE: Screen Capture (T1113)
Tactics: Collection (TA0009)
Data sources: XDR Agent

Windows Problem Steps Recorder (psr.exe), can record screen and clicks. Adversaries may abuse psr.exe to create screen captures and collect them afterward.

## Goal

Evading security controls and collecting screen captures of the desktop.

## Response

Monitor the command-line arguments of psr.exe and the process causality. Validate the following criteria, if none of them are correct, follow incident response procedures: Check the causality of execution and if the TSS script was executed (Microsoft Troubleshooting Script). If output parameters in the command line are executed by the user. If the parent process is known in the organization as a support tool.
