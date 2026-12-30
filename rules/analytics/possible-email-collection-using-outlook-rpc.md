# Possible Email collection using Outlook RPC

ID: analytics/possible-email-collection-using-outlook-rpc
Severity: Informational
Type: analytics_bioc
MITRE: Email Collection: Local Email Collection (T1114.001)
Tactics: Collection (TA0009)
Data sources: XDR Agent

Outlook was executed using RPC by an uncommon parent process, this may be an indication of email collection activities.

## Goal

An attacker is trying to perform email collection or manipulation using Outlook.

## Response

Investigate the endpoint to determine if it's a legitimate process that is supposed to use Outlook in its operation to send or extract emails.
