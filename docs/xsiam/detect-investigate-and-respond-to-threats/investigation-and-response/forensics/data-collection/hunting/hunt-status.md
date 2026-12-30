# Hunt status

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Forensics > Data collection > Hunting > Hunt status
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/forensics/data-collection/hunting/hunt-status
Products: cortex-xsiam
Summary: Monitor Cortex XSIAM hunt searches and results across targeted endpoints.
Hunts consist of searches across multiple endpoints and those searches can take time to return results from all of the targeted endpoints. To view the status of all of the searches contained within a hunt, go to **Investigation & Response** → **Forensics**. From the investigations table, click the investigation link. From the **Collections** tab, select **Hunt** and from the **Status** column of the hunt, click **Actions**. This launches a new browser tab displaying the **Actions** table. Within the **Actions** table, you can scroll or use the filters to see the status of any search within a hunt across any of the targeted endpoints.

Using this information, you can identify the successful and failed searches and take the necessary action in Cortex XSIAM.

- Endpoint name: Agent hostname.
- Endpoint ID: Agent unique ID.
- Action ID: A unique identifier for the agent action.
- Name: Name of search.
- Status: Pending
- Status: In progress
- Status: Completed successfully
- Status: Failed
- Status: Timeout
- Artifact category: Name of category for the search. Example: `Process execution`
- Artifact: Artifact targeted by this search. Example: `Amcache`
- Results: Number of results received for the search.
- Last updated: Latest time results were received for this action.
- Parameters: The string that describes the search parameters. Example: `C:\Users* File Name Regex: *.exe`
- Creation time: Timestamp when the search was created.
