---
description: >-
  Track Cortex XSIAM triage collection and ingestion status for endpoint
  artifacts.
tags:
  - cortex-xsiam
---

# Triage status

You can drill down to the **Actions** table from the status link of the triage to view the search the status of all the artifacts for the triage.

<table><thead><tr><th width="148">Field</th><th>Description</th></tr></thead><tbody><tr><td>Endpoint name</td><td>Agent hostname.</td></tr><tr><td>Endpoint ID</td><td>Agent unique ID.</td></tr><tr><td>Action ID</td><td>Unique identifier for this agent action.</td></tr><tr><td>Type</td><td><p>Type of collection.</p><p>Example: <code>Amcache, File Collection, Event Logs</code></p></td></tr><tr><td>Path</td><td>Path for files, registry path for registry artifacts.</td></tr><tr><td>Status</td><td><p>Displays one of the following statuses of the search:</p><ul><li>Pending: agent action sent</li><li>In progress: SAM not sent</li><li>Results received: received SAM results</li><li>Timeout: SAM timed out</li><li>Ingesting: Ingestion started</li><li>Uploaded: data received, but not parsed</li><li>Ingested: ingestion completed</li><li>Partially ingested: ingested with errors</li><li>Failed: ingestion failed</li></ul></td></tr><tr><td>Details</td><td><p>Shows the detailed output from the ingestion script.</p><p>Example: <code>Ingested X of Y records</code></p></td></tr><tr><td>Collected</td><td>Time the data was collected.</td></tr><tr><td>Download expiration</td><td>Time when bucket data (raw files) is to be deleted.</td></tr><tr><td>Preset</td><td>Name of the triage configuration.</td></tr><tr><td>Collection Type</td><td>Collection type.</td></tr><tr><td>Triage ID</td><td>Unique ID associated with this triage data.</td></tr></tbody></table>
