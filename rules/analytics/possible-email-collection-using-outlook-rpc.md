# Possible Email collection using Outlook RPC
Sev: Informational
Tactic: Collection (TA0009)
Tech: Email Collection: Local Email Collection (T1114.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-email-collection-using-outlook-rpc

## Description

Outlook was executed using RPC by an uncommon parent process, this may be an indication of email collection activities.

## Attacker's goals

An attacker is trying to perform email collection or manipulation using Outlook.

## Investigative actions

Investigate the endpoint to determine if it's a legitimate process that is supposed to use Outlook in its operation to send or extract emails.
