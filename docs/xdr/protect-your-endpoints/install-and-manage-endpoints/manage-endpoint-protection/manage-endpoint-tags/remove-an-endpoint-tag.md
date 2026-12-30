# Remove an endpoint tag

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints > Manage endpoint protection > Manage endpoint tags > Remove an endpoint tag
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/remove-an-endpoint-tag
Products: cortex-xdr
Depending on where you created your tag, Server or Agent, you can choose to edit or remove the tags.

> **Warning:** **Note:**
>
> **Warning:** If you remove the tag and there are assigned users or user groups with scope settings, this can impact user permissions in the system.

### Remove an Endpoint tag from the Cortex XDR agent

Step 1

Navigate to the `Cytool` folder location and open the `CLI` as an administrator.

Step 2

**Cytool Argument:** `cytool endpoint_tags remove "tag1 [,tag2, ...,tagN]"`.

### Remove an Endpoint tag from the Cortex XDR management console

Step 3

Navigate to `Inventory` → `Endpoints` → `All Endpoints` → `Tags` field.

Step 4

Select one or more endpoints, right-click, and select `Endpoint Control` → `Remove Endpoint Tags`.

Step 5

Click `Save`.
