# Investigation timeline
> Review the timeline of events collected during an investigation.
Applies to: XDR CLOUD-RT
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/forensics/forensic-investigations/analysis-and-documentation/investigation-timeline, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/forensics/forensic-investigations/analysis-and-documentation/investigation-timeline

The Timeline page enables you to view the list of forensic artifacts that were tagged. The tags display details of the forensic data collected from the endpoints.

The Timeline table displays the following fields:

| Field | Description |
|---|---|
| Hostname | Name of the host machine. |
| Timestamp | Timestamp associated with the artifact. |
| Type | Forensic artifact of which a tag was added. |
| Description | Name of the timestamp field. |
| Tags | There are three default tags to choose from.

- legitimate

- malicious

- suspicious

You can also create your own tags.
|
| User | User account associated with the forensic artifact. |
| Data | Data summary for the tagged item. |
| Mitre Att\&ck Tactic | Displays the type of MITRE ATT\&CK tactic of the tagged item. |
| Mitre Att\&ck Technique | Displays the type of MITRE ATT\&CK technique of the tagged item. |
| Notes | Displays notes entered by the user. |

1.  Edit a timeline entry:

    You can edit a tag of an artifact in the Timeline table.

    1. Locate the relevant item to update the tag.
    2. Right-click and select Edit timeline entry.
    3. In Edit timeline entry, update the information as required and then click Save to update the changes.
2.  Clear a timeline entry:

    You can remove a tag from the artifact in the Timeline table.

    1. Locate the relevant item to remove the tag.
    2. Right-click and select Clear timeline entry. The tag is removed from the artifact and the row is removed from the Timeline table.
