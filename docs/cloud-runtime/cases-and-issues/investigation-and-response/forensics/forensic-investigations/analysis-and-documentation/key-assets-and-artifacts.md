# Key assets & artifacts

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Forensics > Forensic investigations > Analysis and documentation > Key assets & artifacts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/forensics/forensic-investigations/analysis-and-documentation/key-assets-and-artifacts
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/forensics/forensic-investigations/analysis-and-documentation/key-assets-and-artifacts
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Review key assets and artifacts in an investigation.

Key assets & artifacts are automatically created based on the tagged data from the investigation timeline of the investigation and are divided among the categories:

* Data Access: Displays all the items that have been tagged in the File Access tables.

The following table for Endpoints displays the endpoints that have at least one or more items tagged:

- Endpoint Name: Name of the endpoint.
- Endpoint Type: Mobile
- Endpoint Type: Server
- Endpoint Type: Workstation
- Endpoint Type: Kubernetes Node
- Endpoint Status: Connected
- Endpoint Status: Connected Lost
- Endpoint Status: Deleted
- Endpoint Status: Disconnected
- Endpoint Status: Uninstalled
- Endpoint Status: VDI Pending Login
- Endpoint Status: Forensics Offline
- Endpoint Status: Partial Registration
- Earliest Activity: Timestamp of the earliest tagged item in the incident timeline for the endpoint.
- Latest Activity: Timestamp of the last tagged item in the incident timeline for the endpoint.
- IP Address: List of associated IP addresses.
- IPv6 Address: List of associated IPv6 addresses.
- First Seen: Timestamp of first seen.
- Last Seen: Timestamp of last seen.
- Endpoint Isolated: Pending Isolation Cancellation
- Endpoint Isolated: Pending Isolation
- Endpoint Isolated: Isolated
- Endpoint Isolated: Not Isolated
- Isolation Date: Isolation date of the endpoint.

The following table for Malware shows all the items that have been tagged in the Process Execution or Persistence tables.

- File Name: Name of the artifact collected from the endpoint.
- Path: Executable path.
- Tags: Assigned tags to the artifact.
- SHA256: SHA256 value of the executable file.
- Verdicts: WildFire verdicts.
- User: User name of the person who ran the process.
- Mitre ATT\&CK Tactic: Tactic selected during tagging.
- Mitre ATT\&CK Technique: Technique selected during tagging.
- Platform: Windows
- Platform: macOS
- Platform: Linux
- Platform: Android
- Created: Creation timestamp of the file accessed.
- Accessed: Accessed timestamp of the file accessed.
- Modified: Modified timestamp of the file accessed.

The following table forUsers displays any artifact data with a non-null user field that has been tagged.

- Username: Username of the person who ran the process.
- Domain: Domain of the user's computer.
- ID: UID for macOS and Linux
- ID: SID for Windows
- Earliest Activity: Timestamp of the earliest tagged item in the Incident Timeline for the user.
- Latest Activity: Timestamp of the last tagged item in the Incident Timeline for the user.

The following table for Network Indicators displays the event logs with the IP addresses that have been tagged.

- Indicator: Data field that was tagged.
- Type: IP Address
- Type: Hostname
- Type: URL
- Country: Geolocation data for IP addresses.
- Flag: Flag of the geolocated country.
- Organization: Organization associated with the IP address.

The following table for Data Access displays all the items that have been tagged in the File Access tables.

| Field | Description |
| --- | --- |
| Path | Path of the accessed file. |
| User | User name of the person who accessed the file. |
| Created | Creation timestamp of the file accessed. |
| Accessed | Accessed timestamp of the file accessed. |
| Modified | Modified timestamp of the file accessed. |
| Size | Size of the file. |
