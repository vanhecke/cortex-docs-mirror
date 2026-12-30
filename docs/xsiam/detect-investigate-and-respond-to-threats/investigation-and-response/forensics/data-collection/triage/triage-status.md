# Triage status

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Forensics > Data collection > Triage > Triage status
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/forensics/data-collection/triage/triage-status
Products: cortex-xsiam
Summary: Track Cortex XSIAM triage collection and ingestion status for endpoint artifacts.
You can drill down to the **Actions** table from the status link of the triage to view the search the status of all the artifacts for the triage.

- Endpoint name: Agent hostname.
- Endpoint ID: Agent unique ID.
- Action ID: Unique identifier for this agent action.
- Type: Type of collection. Example: `Amcache, File Collection, Event Logs`
- Path: Path for files, registry path for registry artifacts.
- Status: Pending: agent action sent
- Status: In progress: SAM not sent
- Status: Results received: received SAM results
- Status: Timeout: SAM timed out
- Status: Ingesting: Ingestion started
- Status: Uploaded: data received, but not parsed
- Status: Ingested: ingestion completed
- Status: Partially ingested: ingested with errors
- Status: Failed: ingestion failed
- Details: Shows the detailed output from the ingestion script. Example: `Ingested X of Y records`
- Collected: Time the data was collected.
- Download expiration: Time when bucket data (raw files) is to be deleted.
- Preset: Name of the triage configuration.
- Collection Type: Collection type.
- Triage ID: Unique ID associated with this triage data.
