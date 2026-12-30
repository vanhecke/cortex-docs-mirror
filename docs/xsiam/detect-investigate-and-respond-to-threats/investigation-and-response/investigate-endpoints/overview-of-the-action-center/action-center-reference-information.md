# Action Center reference information

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Investigate endpoints > Overview of the Action Center > Action Center reference information
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-endpoints/overview-of-the-action-center/action-center-reference-information
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-endpoints/overview-of-the-action-center/action-center-reference-information
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-endpoints/overview-of-the-action-center/action-center-reference-information
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review Cortex XSIAM Action Center fields, statuses, and action details.

The following table describes both the default and additional optional fields that you can view from the **All Actions** tab of the **Action Center** and lists the fields in alphabetical order.

- Action Type: Type of action initiated on the endpoint.
- Agent Restart: **In progress:** Action initiated, but no start indication from agent after stop.
- Agent Restart: **Failed:** Agent reports failed back to the Cortex XSIAM server if it was started after more than 10 minutes after restart initiation.
- Agent Restart: **Expired:** After 4 days.
- Agent Restart: **Success:** Agent reports success to the Cortex XSIAM server if it was started within 10 minutes after restart initiation.
- Created By: Name of the user who initiated the action.
- Creation Timestamp: Date and time the action was created.
- Description: Action scope of affected endpoints and additional data relevant to each of the specific actions, such as agent version, file path, and file hash.
- Expiration Date: Agent Uninstall
- Expiration Date: Agent Upgrade
- Expiration Date: Files Retrieval
- Expiration Date: Isolate
- Expiration Date: Cancel Endpoint Isolation
- Status: Current status of the action.
- : **Additional data:** If additional details are available for an action or for specific endpoints, you can pivot to the **Additional data** view. You can also export the additional data to a TSV file. The page can include details in the following fields but varies depending on the type of action.
- Endpoint Name: Target host name of each endpoint for which an action was initiated.
- IP Addresses: IP address associated with the endpoint.
- Status: Status of the action for the specific endpoint. (Linux)—**Completed with Partial Success** for a single endpoint that did not complete the action successfully.
- Action Last Update: Time at which the last status update occurred for the action.
- Advanced Analysis: For **Retrieve issue data** requests related to Cortex XSIAM issues triggered by exploit protection modules, Cortex XSIAM can analyze the memory state for additional verdict verification. This field displays the analysis progress and resulting verdict.
- Action Parameters: Summary of the action including the issue name and ID.
- Additional Data | Malicious Files: Additional data, if any is available, for the action. For malware scans, this field is titled **Malicious Files** and indicates the number of malicious files identified during the scan.
