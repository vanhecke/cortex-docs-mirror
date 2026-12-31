# Remove an endpoint tag
> Remove endpoint tags that are no longer needed in Cortex.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../../../install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/remove-an-endpoint-tag.md`
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/remove-an-endpoint-tag, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/remove-an-endpoint-tag

[only XSIAM]

Depending on where you created your tag - Server or Agent, you can choose to edit or remove the tag.

[/only]

[only CLOUD-RT]

Depending on where you created your tag, Server or Agent, you can choose to edit or remove the tags.

[/only]

**Warning:**
**Note:**
If you remove the tag and there are assigned users or user groups with scope settings, this can impact user permissions in the system.

### Remove an Endpoint tag from the Cortex XDR agent

1. Navigate to the Cytool folder location and open the CLI as an administrator.
2. Cytool Argument: `cytool endpoint_tags remove "tag1 [,tag2,...,tagN]"`.

[only XSIAM]

### Remove an Endpoint tag from Cortex XSIAM

[/only]

[only CLOUD-RT]

### Remove an Endpoint tag from the Cortex Cloud management console

[/only]

1. Navigate to **Inventory → Endpoints → All Endpoints → Tags field**.
2. Select one or more endpoints, right-click, and select **Endpoint Control → Remove Endpoint Tags**.
3. Click **Save**.
