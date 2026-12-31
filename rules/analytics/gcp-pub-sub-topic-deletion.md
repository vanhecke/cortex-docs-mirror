# GCP Pub/Sub Topic Deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Service Stop (T1489)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gcp-pub-sub-topic-deletion

## Description

A GCP Pub/Sub topic was deleted, might affect workflows due to interrupts within the Pub/Sub pipeline.

## Attacker's goals

Interrupt business services.

## Investigative actions

Check which services were affected due to the Pub/Sub topic deletion. Check The cloud identity activity prior/after the topic deletion.
