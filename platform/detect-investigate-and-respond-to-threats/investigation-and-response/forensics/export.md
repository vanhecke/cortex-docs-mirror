# Export
> Export Cortex forensic collection data for retention or offline analysis.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/forensics/export, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/forensics/forensic-investigations/export, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/forensics/forensic-investigations/export

You can export the data collection for long-term retention or offline analysis.

[only XSIAM]

From the collections page, choose a search item from a hunt collection or the endpoint from a triage collection and click the export icon ([icon: forensics export icon]). For export of all items, select the **Export All** option from the **Exports** button at the top of the **Collections** page.

**Note:**
You can export a collection more than once.

[/only]

[only XDR CLOUD-RT]

From the collections page, choose a search item from a hunt collection or the endpoint from a triage collection and click the export icon ([[icon: forensics export icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/GD6sG6FlxDWxAn13_eZuUQ/Qan6jx7bcM49FGkrF6lrlg-GD6sG6FlxDWxAn13_eZuUQ)). For export of all items, select the Export All option from the Exports button at the top of the Collections page.

You can export a collection more than once.

[/only]

To view the status of the export, click the **Exports** button.

The **Investigation Exports** table displays the status of the requested exports for the selected collection. The compressed export data expires from the bucket after 30 days.

| Field | Description |
|---|---|
| Collection name | Displays the name of the triage or hunt. For triage, the endpoint name of the triaged host is displayed. |
| Exported | Displays the time when the exported package was created (compressed). |
| Exported by | Displays the name of the user who requested the export. |
| Export expiration | Displays the timestamp of when the bucket data (compressed data) will be deleted. The timestamp changes to red after the timestamp and the last column shows _Expired_. |
| Status | Indicates how many tables from the collections have been successfully exported to a bucket. |
| Download button | Enables you to download the compressed (zip) export of the collection. |
| Bin icon | Enables you to delete the compressed export file. |
