# Monitor agent upgrade status

Path: Cortex Cloud Runtime Security > Endpoint security > Install and manage endpoints > Manage endpoint protection > Monitor agent upgrade status
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/monitor-agent-upgrade-status
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/monitor-agent-upgrade-status
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-runtime, cortex-cloud

From Cortex Cloud, you have full visibility into the Cortex XDR agent upgrade status on the endpoint. You can monitor the Cortex XDR agent statuses in **Inventory** → **Endpoints** → **All** **Endpoints**. If the upgrade status fields are missing, add them.

### Cortex XDR agents report upgrade statuses as follows:

- **Last upgrade status**: **In Progress:** This is the first stage shown when an upgrade is initiated (There is no Pending status).
- **Last upgrade status**: **Completed Successfully**
- **Last upgrade status**: **Failed**
- **Last upgrade status**: **No Upgrade:** No upgrade of any type has been initiated for the endpoint. Newly installed endpoints will also show this status until an upgrade is initiated by one of the upgrade methods.
- **Last upgrade status time**: Displays a timestamp for the last time the upgrade status changed for each endpoint. This column can be filtered by date and time.
- **Last upgrade failure reason**: When relevant, displays the reason for an upgrade failure. This column can be filtered by free text.
- **Last upgrade source**: **Manual Server Upgrade:** The upgrade was manually initiated from the server.
- **Last upgrade source**: **Auto Upgrade:** The endpoint was automatically upgraded according to the upgrade policy.
- **Last upgrade source**: **Local Manual Upgrade:** The upgrade was manually initiated at the endpoint side.
