# Downgrade a Cortex XDR agent

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Manage endpoint protection > Downgrade a Cortex XDR agent
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/downgrade-a-cortex-xdr-agent
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/downgrade-a-cortex-xdr-agent
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/downgrade-a-cortex-xdr-agent
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Roll back a Windows Cortex XDR agent to an earlier version from Cortex XSIAM.

Agent downgrade rolls back a Cortex XDR agent on a Windows endpoint from its current version to an earlier version, without uninstalling and reinstalling the agent. The endpoint keeps its original endpoint ID in Cortex XSIAM, so its history, group membership and policy assignments are preserved after the downgrade completes.

Use agent downgrade for a deliberate, controlled rollback in special circumstances, not as a routine or scheduled operation.

**Required permissions:** Instance Administrator or Account Admin.

You can downgrade a single endpoint from the **All Endpoints** table, or up to 200 endpoints in one action from the **Action Center**. You can also downgrade endpoints with the public API.

A downgrade always requires the endpoint to restart. The earlier agent version is fully installed only after the restart.

## Eligibility

An endpoint can be downgraded when all of the following apply:

* It's a Windows server or workstation, x86_64 or ARM.
* Its status is **Connected** or **Disconnected**.
* Both the installed agent and the target version are 9.3.0 or later, and the installed version is later than the target version.
* Auto-upgrade is disabled for the agent. If auto-upgrade is enabled, the agent upgrades again right after the downgrade, so disable it in the applicable policy first.
* The agent uses a standard installation. VDI installations of all types aren't supported.
* No upgrade or downgrade is already pending or in progress on the endpoint.
* The target version exists as an installation package (distribution) in Cortex XSIAM and supports the endpoint's operating system.
* The target version is on the same release track as the installed agent: a Critical Environment (CE) agent can be downgraded only to a CE version, and a regular agent only to a regular version.
* If a content freeze is in place, the frozen content version is valid for the target agent version.

When you downgrade across major versions, the agent is downgraded to the latest minor version of the target major version. For example, if both 9.3.0 and 9.3.1 exist, a downgrade from 9.4.0 goes to 9.3.1.

## Downgrade an agent from the All Endpoints table

> **Note:** This action is hidden by default. To see it, hold **Alt** while you right-click the endpoint.

1. Go to **Inventory → Endpoints → All Endpoints**.
2. Hold **Alt**, right-click the endpoint, and then select **Endpoint control → Downgrade agent version**.
3. Under **Installation package**, select the **Windows** version to downgrade to. Only eligible versions are listed.
4.  Under **Schedule**, set when the Cortex XDR agent can downgrade:

    * **Days**: The days of the week on which the downgrade can run.
    * **Time range**: **All day**, or **Custom** with a **From** and **To** time at least 2 hours apart.

    The time range uses the endpoint's local time zone. If the downgrade doesn't run within 7 days, it isn't attempted.
5. Select a **Reboot method**:
   * **Automatic**: The endpoint restarts automatically to complete the downgrade.
   * **Manual**: The downgrade doesn't complete until someone restarts the endpoint.
6.  Click **Downgrade**.

    A notification confirms that the downgrade action started.
7. Track the progress in the **Action Center** or in the **All Endpoints** table. For more information, see [Track a downgrade](#track-a-downgrade).

## Downgrade agents from the Action Center

1. Go to the **Action Center** and create a new action.
2. Select **Agent Downgrade**.
3. Select the **Windows Downgrade Version**. The versions listed are based on the installation packages available in Cortex XSIAM.
4.  Under **Downgrade Timeframe & reboot**, set the days and time range when the downgrade can run, and select a **Reboot Method**: **Automatic Reboot** or **Manual Reboot**.

    With **Manual Reboot**, the downgrade doesn't complete, and the endpoint stays unmanaged and unprotected, until it restarts.
5. Select the endpoints to downgrade, up to 200. Eligibility filters are applied automatically, so you can select only eligible endpoints.
6. Review the summary and confirm the action.
7. Track the progress in the **Action Center** or in the **All Endpoints** table. For more information, see [Track a downgrade](#track-a-downgrade).

## Track a downgrade

* In the **Action Center**, downgrade actions show the standard statuses: **Pending**, **In Progress**, **Completed** and **Failed**.
* A downgrade with no response for 90 minutes shows as **Lost Communication**.
* You can cancel a downgrade while it's pending or in progress. After it completes, you can't cancel it.

## Downgrade agents with the API

Use the **Downgrade Agents** endpoint, `POST /public_api/v1/endpoints/downgrade`, to downgrade up to 2,000 endpoints in a single request. If any endpoint in the request isn't eligible, the whole request fails and no endpoint is downgraded. For the request format and the full list of eligibility checks, see Downgrade Agents in the **Endpoint Management** section of the Cortex XSIAM API reference.
