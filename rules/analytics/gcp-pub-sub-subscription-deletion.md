# GCP Pub/Sub Subscription Deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Service Stop (T1489)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gcp-pub-sub-subscription-deletion

## Description

A GCP Pub/Sub subscription was deleted. An attacker might use this technique to affect business workflows.

## Attacker's goals

Interrupt business services.

## Investigative actions

Check which services were affected due to the Pub/Sub deletion. Check The cloud identity activity prior/after the subscription deletion.
