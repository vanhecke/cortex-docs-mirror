# Pause endpoint protection

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Response actions > Pause endpoint protection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/response-actions/pause-endpoint-protection
Products: cortex-xsiam
Summary: Temporarily pause Cortex XSIAM endpoint protection for approved troubleshooting or maintenance tasks.
As of agent 7.7 and above, you can pause the agent protection capabilities on one or more endpoints while the agent remains fully connected to Cortex XSIAM. When protection is paused, the agent runs with all prevention profiles disabled, meaning nothing is blocked, quarantined, or terminated on the endpoint. EDR telemetry collection is not affected. The agent continues to collect and forward endpoint events to Cortex XSIAM, and the server can still push policy and response actions to the agent. When you are ready, you can resume the endpoint protection.

> **Note:** Pausing your endpoint protection modules leaves your machines exposed to risks.

### How to pause endpoint protection modules

1. Go to **Inventory→ Endpoints** → **All Endpoints**.
2. In the **All Endpoints** page, select the endpoints on which you want to pause protection, right-click and select **Endpoint Contro**l → **Pause Endpoint Protection**.
3.  Verify the endpoints, add an optional comment that appears in the Management Audit log, and **Pause** the protection.

    Paused endpoints display a pause icon in the **Endpoint Name** field, and one of the following the action statuses in **Manual Protection Pause** field:

    * Protection Active
    * Pending Pause
    * Protection Paused
    * Pending Activation
4.  When you are ready to resume protection, select the paused endpoints, right-click and select **Endpoint Control** → **Resume Endpoint Protection** and **Resume** protection on the listed endpoints.

    The **All Endpoint** table fields are updated accordingly.
5.  Track your pause and resume endpoint protection actions.

    Go to I**nvestigation & Response** → **Response** → **Action Center** and locate **Action Type** **Pause Endpoint Protection** or **Resume Endpoint Protection**.
