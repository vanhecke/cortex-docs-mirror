---
description: Export forensic investigation data and results.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Export

You can export the data collection for long-term retention or offline analysis.

From the collections page, choose a search item from a hunt collection or the endpoint from a triage collection and click the export icon ([![forensics\_export\_icon.png](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABkAAAAZCAYAAADE6YVjAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAFCSURBVEhL7ZYxioNQEIZnF2OOkUoQLNUuB1BBsBainR7B0tIqF0hlkQuI17DUSnsbsRSiwbfRDLhmN67Z4MJCvsb5fx78jDMP3hu5AAvzjt9FeYU8xJ+EzNqu4/EIh8MBqqpCZwzDMOC6LrAsi84NXchPbLdbUhQFqq+EYUgkSSJlWaIzZlYIz/NY3cf3fWIYBjmdTugMPDUTXdexAjBNEziOg/1+j84nMGySe53c+k3TEFEUUQ081QlN0yAIAqiq2muKoqBt274egWGTzJnJFIvdE9u2Icuyq8CwSX7TSRzHRFEUkqYpmXUZu/8eRRGqabr55HmOCmCz2SzXSZIkRJblvpPFQna7XR/Q8T+3y7IsrAZmhazXa6jrGtV9ujOXWaAamLVdnudBEARwPp/R+Z7VagWapoHjOOhceb1WHgDgAwRBOaXc+JsuAAAAAElFTkSuQmCC)](https://docs-cortex.paloaltonetworks.com/viewer/attachment/bKDBlplrokDJKA~h8O9o6A/C8jErvEZp~zbBgvmTTTZ2A-bKDBlplrokDJKA~h8O9o6A)). For export of all items, select the Export All option from the Exports button at the top of the Collections page.

You can export a collection more than once.

To view the status of the export, click the Exports button.

The Investigation Exports table displays the status of the requested exports for the selected collection. The compressed export data expires from the bucket after 30 days.

| Field             | Description                                                                                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Collection name   | Displays the name of the triage or hunt. For triage, the endpoint name of the triaged host is displayed.                                                                                    |
| Exported          | Displays the time when the exported package was created (compressed).                                                                                                                       |
| Exported by       | Displays the name of the user who requested the export.                                                                                                                                     |
| Export expiration | <p>Displays the timestamp of when the bucket data (compressed data) will be deleted.</p><p>The timestamp changes to red after the timestamp and the last column shows <em>Expired</em>.</p> |
| Status            | Indicates how many tables from the collections have been successfully exported to a bucket.                                                                                                 |
| Download button   | Enables you to download the compressed (zip) export of the collection.                                                                                                                      |
| Bin icon          | Enables you to delete the compressed export file.                                                                                                                                           |
