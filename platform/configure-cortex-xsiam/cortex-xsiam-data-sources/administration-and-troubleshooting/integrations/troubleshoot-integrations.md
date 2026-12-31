# Troubleshoot Integrations
> Troubleshoot integration issues in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: automations-and-soar
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/troubleshoot-integrations, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/administration-and-troubleshooting/integrations/troubleshoot-integrations, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/integrations/troubleshoot-integrations, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/integrations/troubleshoot-integrations, data-security-documentation/cortex-data-security-data-sources-and-connectors/administration-and-troubleshooting/integrations/troubleshoot-integrations, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/troubleshoot-integrations

The **Troubleshooting Instances** dashboard provides you with insight into command execution errors. When troubleshooting integrations, we recommend the following steps:

[only XSIAM AGENTIX]

* Use the **Test** button in the integration instance.
* Verify the integration settings. Check settings, such as usernames, URLs, and passwords.
*   Download the debug log file and review its contents.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

* Use the **Test** button in the integration instance.
* Verify the integration settings. Check settings such as usernames, URLs, and passwords.
*   Download the debug log file and review its contents.

[/only]

    In the following example, you receive a 401 unauthorized error code after testing the integration.

[only XSIAM AGENTIX]

    Click **Run Test & Download Debug Log** to download the debug file locally. You can verify what server the URL request is being forwarded to and any other reasons as to why you received this error code. The 401 unauthorized error code usually relates to invalid credentials, expired tokens, or incorrect API settings.
* Enable verbose or debug-level logging on the integration.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

    [icon: integration error]

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

    Click **Run Test & Download Debug Log**, to download the debug file locally. You can verify what server the URL request is being forwarded to and any other reasons as to why you received this error code. The 401 unauthorized error code usually relates to invalid error credentials, expired tokens, or incorrect API settings.
* Enable verbose or debug-level logging on the integration.

[/only]

**Note:**
If an integration instance consistently encounters API rate limits when running on the tenant, consider configuring the instance to run on an engine to change the source of the outbound traffic.

[only XSIAM]

If you can't fix the integration, contact Customer Support for further assistance.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM AGENTIX]

If you are unable to fix the integration, contact Customer Support for further assistance.

[/only]
