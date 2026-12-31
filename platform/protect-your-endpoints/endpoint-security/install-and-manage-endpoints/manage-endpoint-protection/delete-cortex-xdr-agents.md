# Delete Cortex XDR agents
> Delete Cortex XDR agents from Cortex when endpoints are decommissioned.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/delete-cortex-xdr-agents, cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/delete-cortex-xdr-agents, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/delete-cortex-xdr-agents

[only XDR]

### Delete endpoints from Cortex XDR tenant views

[/only]

[only CLOUD-RT]

Delete endpoints from Cortex Cloud tenant views.

[/only]

If you have an endpoint that you no longer want to track through Cortex, for example, if the endpoint disconnected from Cortex, or an endpoint where the Cortex XDR agent was uninstalled, you can delete the endpoint from the Cortex tenant views.

[only XSIAM CLOUD-RT]

Deleting an endpoint triggers the following lifespan flow:

[/only]

[only XDR]

#### Deleting an endpoint triggers the following lifespan flow

[/only]

* The endpoint status changes to **Deleted** , and the license returns immediately to the license pool. After a retention period of 90 days, the agent is deleted from the database and is displayed in Cortex as Endpoint Name - `N/A (Deleted)`.
* Data associated with the deleted endpoint is displayed in the Action Center tables and in the Causality View for the standard 90-day retention period.
* Alerts that already include the endpoint data at the time of alert creation are not affected.

[only XSIAM CLOUD-RT]

Additionally, Cortex automatically deletes agents after a long period of inactivity.

[/only]

[only XDR]

#### Additionally, Cortex XDR automatically deletes agents after a long period of inactivity

[/only]

* **Standard agents** are deleted after 180 days of inactivity. Where day one is the first 24 hours of continuous inactivity.
* **VDI and TS agents** are deleted after 6 hours of inactivity.

**Note:**
**Note:**
To reinstate an endpoint, you have to uninstall and reinstall the agent.

The following workflow describes how to delete the Cortex XDR agent from one or more Windows, Mac, or Linux endpoints.

[only XSIAM XDR]

1. Select **Inventory → Endpoints → All Endpoints**.
2. Right-click the endpoint you want to remove.

[/only]

[only CLOUD-RT]

Select Inventory → Endpoints → All Endpoints.

Right-click the endpoint you want to remove.

[/only]

You can also select multiple endpoints if you want to perform a bulk delete.

[only XSIAM XDR]

3. Select **Endpoint Control → Delete Endpoint**.

[/only]

[only CLOUD-RT]

Select Endpoint Control → Delete Endpoint.

[/only]
