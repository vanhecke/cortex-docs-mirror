# Troubleshoot Salesforce connection issues
> Troubleshoot Salesforce connector connection issues in Cortex, including refresh token and session errors.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/salesforce/ingest-and-run-salesforce-automation-and-remediation/troubleshoot-connection-issues, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/salesforce/ingest-and-run-salesforce-automation-and-remediation/troubleshoot-salesforce-connection-issues, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/salesforce/ingest-and-run-salesforce-automation-and-remediation/troubleshoot-salesforce-connection-issues, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/salesforce/ingest-and-run-salesforce-automation-and-remediation/troubleshoot-salesforce-connection-issues, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/salesforce/ingest-and-run-salesforce-automation-and-remediation/troubleshoot-salesforce-connection-issues

If your Salesforce connector fails to connect or shows `invalid_grant or INVALID_SESSION_ID` errors, it may be due to a broken token chain caused by the Salesforce **Refresh Token Rotation** (RTR) setting. To resolve this, you must delete your connector and add it again to reset the connection and establish a new, valid token chain.

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. In the table, search for **Salesforce** and select it. From the list of Salesforce instances, right click your connector instance and select **Delete**.
3. Follow the steps under [Task 6. Configure the Salesforce connector in Cortex](../../salesforce.md) to use the wizard to add the connector again with the same domain, consumer key and consumer secret for authentication.

### Example connection errors

`SALESFORCE_LOGS: failed to set include logs interval filter: INVALID_SESSION_ID SALESFORCE_STREAMS: failed to refresh access token: update access token failed: auth request failed with status 400 (domain=nosoftware-page-8329, grant_type=refresh_token): invalid_grant: expired access/refresh token SALESFORCE_SOQL_EVENTS: failed to load object query fields: ........`
