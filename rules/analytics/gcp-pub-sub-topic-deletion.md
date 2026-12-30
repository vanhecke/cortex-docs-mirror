# GCP Pub/Sub Topic Deletion

ID: analytics/gcp-pub-sub-topic-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Service Stop (T1489)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP Pub/Sub topic was deleted, might affect workflows due to interrupts within the Pub/Sub pipeline.

## Goal

Interrupt business services.

## Response

Check which services were affected due to the Pub/Sub topic deletion. Check The cloud identity activity prior/after the topic deletion.
