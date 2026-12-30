# Troubleshoot Integrations

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Administration and troubleshooting > Integrations > Troubleshoot Integrations
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/troubleshoot-integrations
Products: cortex-xsiam, automations-and-soar
Summary: Troubleshoot integration issues in Cortex XSIAM.
The **Troubleshooting Instances** dashboard provides you with insight into command execution errors. When troubleshooting integrations, we recommend the following steps:

* Use the **Test** button in the integration instance.
* Verify the integration settings. Check settings, such as usernames, URLs, and passwords.
*   Download the debug log file and review its contents.

    In the following example, you receive a 401 unauthorized error code after testing the integration.

    

    Click **Run Test & Download Debug Log** to download the debug file locally. You can verify what server the URL request is being forwarded to and any other reasons as to why you received this error code. The 401 unauthorized error code usually relates to invalid credentials, expired tokens, or incorrect API settings.
* Enable verbose or debug-level logging on the integration.

> **Note:** If an integration instance consistently encounters API rate limits when running on the tenant, consider configuring the instance to run on an engine to change the source of the outbound traffic.

If you can't fix the integration, contact Customer Support for further assistance.
