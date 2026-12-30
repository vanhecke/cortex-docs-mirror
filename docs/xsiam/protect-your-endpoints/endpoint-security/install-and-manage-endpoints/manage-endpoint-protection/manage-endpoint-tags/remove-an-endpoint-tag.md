# Remove an endpoint tag

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Manage endpoint protection > Manage endpoint tags > Remove an endpoint tag
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/remove-an-endpoint-tag
Products: cortex-xsiam
Summary: Remove endpoint tags that are no longer needed in Cortex XSIAM.
Depending on where you created your tag - Server or Agent, you can choose to edit or remove the tag.

> **Warning:** **Note:**
>
> **Warning:** If you remove the tag and there are assigned users or user groups with scope settings, this can impact user permissions in the system.

### Remove an Endpoint tag from the Cortex XDR agent

1. Navigate to the Cytool folder location and open the CLI as an administrator.
2. Cytool Argument: `cytool endpoint_tags remove "tag1 [,tag2,...,tagN]"`.

### Remove an Endpoint tag from Cortex XSIAM

1. Navigate to **Inventory → Endpoints → All Endpoints → Tags field**.
2. Select one or more endpoints, right-click, and select **Endpoint Control → Remove Endpoint Tags**.
3. Click **Save**.
