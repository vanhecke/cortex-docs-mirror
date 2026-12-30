# Set up agent settings profiles

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up agent settings profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles
Products: cortex-xsiam
Summary: Configure Cortex XDR agent settings profiles for endpoint communication, upgrades, and protection behavior in Cortex XSIAM.
Part: 6 of 6
### Settings by agent type

In Agent Settings profiles, each agent applies the settings on the tab for its agent type: Standard agents use the **Standard** tab and Cloud Optimized agents use the **Cloud Optimized** tab (Linux). **General Information** is above the tabs and applies to all agent types. The Standard tab includes every setting described in the platform sections above.

#### Settings shared by agent types

You set the following on the **Standard** tab, and they apply to both agent types. The Cloud Optimized tab shows these settings, but you can't change them there.

* Content Configuration
* Agent Auto-Upgrade
* Download Source

#### Cloud Optimized tab (Linux)

On the Cloud Optimized tab, you set **Disk Quota**. Cloud Optimized agents use the **Agent Proxy Settings** from the Standard tab.

For each setting, the matching step in the Linux sections describes the options available.
