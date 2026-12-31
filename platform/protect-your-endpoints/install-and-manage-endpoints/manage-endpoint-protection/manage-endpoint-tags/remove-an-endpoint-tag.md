# Remove an endpoint tag
Applies to: XDR
Other versions: XSIAM CLOUD-RT `../../../endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/remove-an-endpoint-tag.md`
src: cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/remove-an-endpoint-tag

Depending on where you created your tag, Server or Agent, you can choose to edit or remove the tags.

**Warning:**
**Note:**
If you remove the tag and there are assigned users or user groups with scope settings, this can impact user permissions in the system.

### Remove an Endpoint tag from the Cortex XDR agent

Navigate to the `Cytool` folder location and open the `CLI` as an administrator.

**Cytool Argument:** `cytool endpoint_tags remove "tag1 [,tag2, ...,tagN]"`.

### Remove an Endpoint tag from the Cortex XDR management console

Navigate to `Inventory` → `Endpoints` → `All Endpoints` → `Tags` field.

Select one or more endpoints, right-click, and select `Endpoint Control` → `Remove Endpoint Tags`.

Click `Save`.
