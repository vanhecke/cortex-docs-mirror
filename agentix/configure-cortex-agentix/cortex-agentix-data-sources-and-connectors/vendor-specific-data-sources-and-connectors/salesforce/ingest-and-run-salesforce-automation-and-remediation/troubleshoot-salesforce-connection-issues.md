---
description: >-
  Troubleshoot Salesforce connector connection issues in Cortex AgentiX,
  including refresh token and session errors.
---

# Troubleshoot Salesforce connection issues

If your Salesforce connector fails to connect or shows `invalid_grant or INVALID_SESSION_ID` errors, it may be due to a broken token chain caused by the Salesforce **Refresh Token Rotation** (RTR) setting. To resolve this, you must delete your connector and add it again to reset the connection and establish a new, valid token chain.

1. In Cortex AgentiX, navigate to **Settings** → **Data Sources & Integrations**.
2. In the table, search for **Salesforce** and select it. From the list of Salesforce instances, right click your connector instance and select **Delete**.
3. Follow the steps under [Task 6. Configure the Salesforce connector in Cortex AgentiX](..#task-6.-configure-the-salesforce-connector-in-cortex-agentix) to use the wizard to add the connector again with the same domain, consumer key and consumer secret for authentication.

### Example connection errors

`SALESFORCE_LOGS: failed to set include logs interval filter: INVALID_SESSION_ID SALESFORCE_STREAMS: failed to refresh access token: update access token failed: auth request failed with status 400 (domain=nosoftware-page-8329, grant_type=refresh_token): invalid_grant: expired access/refresh token SALESFORCE_SOQL_EVENTS: failed to load object query fields: ........`

<br>
