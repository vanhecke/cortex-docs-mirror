# Manage the Agent Deployment Notifications for Mac

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for MacOS > Manage the Agent Deployment Notifications for Mac
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-macos/manage-the-agent-deployment-notifications-for-mac
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: An overview of user notifications for the Cortex XDR agent during installation, upgrade, and removal on a Mac.
When you install, upgrade, or remove the Cortex XDR agent from your Mac endpoint, both the operating system and the Cortex XDR agent prompt specific notifications the end user has to approve. The operating system notifications are in line with Apple’s security improvements that started from macOS 10.15.4, which included the deprecation of kernel extensions by third-party providers. As a result, Cortex XDR agent 7.1 and later releases no longer use the kernel extension. Instead, the agent is designed to deploy two System Extensions.

Since the 7.1 release, the Cortex XDR agent deploys the Endpoint Security extension to monitor system events, and since the 7.2.1 agent release, a Network extension was added to monitor network events. Together, these two System extensions provide full coverage of the endpoint traffic and replace the deprecated kernel extension. To suppress the extension notifications for the Cortex XDR agent installation process, refer to [Install the Cortex XDR Agent Using JAMF](install-the-cortex-xdr-agent-for-mac/install-the-cortex-xdr-agent-using-jamf.md). For a one-click installation using a MDM of your choice, refer to [Install with a Unified Configuration Profile for MDMs](install-the-cortex-xdr-agent-for-mac/install-with-a-unified-configuration-profile-for-mdms.md).

The following tables describe the extension and notification approval workflow the end user is required to perform on a Mac endpoint during agent installation, upgrade, and removal processes.

#### Installing a Cortex XDR agent

The following table describes the extension approval workflow the end user is required to perform on the endpoint during agent installation, when performed manually or using an MDM.

- Install a Cortex XDR agent: **Endpoint Security extension**—Requires user approval. Can be suppressed in your MDM profile.
- Install a Cortex XDR agent: **Network extension**—Requires user approval. Can be suppressed in your MDM profile.
- Install a Cortex XDR agent: **Network content filter**—Requires user approval. Can be suppressed in your MDM profile. You can also suppress this operating system prompt by uploading a configuration file provided by Palo Alto Networks.

#### Upgrading a Cortex XDR agent

The following table describes the extension approval workflow the end user is required to perform on the endpoint during agent upgrade, when performed manually or using an MDM.

- Upgrade a Cortex XDR agent: **Endpoint Security extension**—If already allowed during initial agent installation, nothing to allow during upgrade. Otherwise, allow once. Can be suppressed in your MDM profile.
- Upgrade a Cortex XDR agent: **Network extension**—If already allowed during initial agent installation, nothing to allow during upgrade. Otherwise, allow once. Can be suppressed in your MDM profile.
- Upgrade a Cortex XDR agent: **Network content filter**— If you are using an MDM to deploy the agents in your networks, you can suppress this operating system prompt by uploading a configuration file provided by Palo Alto Networks. Otherwise, if you are upgrading from a 7.2.1 agent or later and approval was already provided, nothing to allow during upgrade.

#### Removing a Cortex XDR agent

The following table describes the approval workflow the end user is required to perform on the endpoint during agent removal, when performed manually or using an MDM.

- Remove a Cortex XDR agent: User approval and password are required by Apple for each System extension. In the current operating system release, you cannot suppress this option in your MDM profile, and will be required to approve twice.
