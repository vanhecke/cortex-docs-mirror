# GCP Pub/Sub Subscription Deletion

ID: analytics/gcp-pub-sub-subscription-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Service Stop (T1489)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP Pub/Sub subscription was deleted. An attacker might use this technique to affect business workflows.

## Goal

Interrupt business services.

## Response

Check which services were affected due to the Pub/Sub deletion. Check The cloud identity activity prior/after the subscription deletion.
