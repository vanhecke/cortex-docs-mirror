# Clear agent database
Applies to: CLOUD-RT
Other versions: XDR `../../../protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/clear-agent-database.md`; XSIAM `../../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/clear-agent-database.md`
src: cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/clear-agent-database

Learn how to clear the Cortex XDR agent database.

If one or more Cortex XDR agents are having issues, you can attempt a reset by clearing the Cortex XDR agent state of one or more endpoints.

**Note:**
**Note:**
Clearing the agent database is supported on all platforms with Cortex XDR agent version 7.9 or later, and is available only when using the debugging mode.

### Clear the agent database

### Select the endpoints

* Go to **Inventory** → **Endpoints** → **All Endpoints**.
* Select the endpoints whose databases you want to clear.

### Open the debugging menu

* On Windows, press `Alt` and right-click.
* On macOS, press `Option` and right-click.
* Select **Endpoint Control** → **Clear Agent Database**.

### Track the action

* Go to **Investigation & Response** → **Response** → **Action Center**.
* In **All Actions**, filter **Action Type** by **Agent Database Cleanup**.

**Warning:**
**Note:**
You can only right-click to cancel the clear agent database for actions with a pending status.
