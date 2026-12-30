# Configure Cortex XDR Agent for Mac

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for MacOS > Configure Cortex XDR Agent for Mac
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-macos/configure-cortex-xdr-agent-for-mac
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: Run the wizard to guide you through the settings to enable the agent to run on the macOS endpoint.
As part of the agent installation on a macOS endpoint, as a non-MDM user, you can run the installation check option from the agent installer. The installation check launches a wizard, which guides you through the settings required to enable the agent to run on the endpoint.

1. In the installer, from the **Installation Check** option, select **Continue** to launch the Cortex XDR Configuration Wizard.
2. Navigate through the pages of the wizard:
   * Welcome page
   * **System Extensions & Network Filters**—Select Cortex XDR system extensions and enable the Cortex XDR Web Content Filter notification to monitor network events.
   * **Full Disk Access page**—Drop the applications into the **Full Disk Access** list offered in the wizard.
   * **Notifications**—Enable notifications for Cortex XDR agent.
3. In the Summary page, if all permissions were added successfully, select **Done**. If permissions were not added correctly, select **Go Back** to adjust the settings.
