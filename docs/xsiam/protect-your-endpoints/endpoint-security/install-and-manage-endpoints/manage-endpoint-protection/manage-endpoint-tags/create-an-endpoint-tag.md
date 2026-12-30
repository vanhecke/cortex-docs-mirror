# Create an endpoint tag

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Manage endpoint protection > Manage endpoint tags > Create an endpoint tag
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-tags/create-an-endpoint-tag
Products: cortex-xsiam
Summary: Create endpoint tags for endpoint organization and policy targeting in Cortex XSIAM.
An endpoint tag can be created during installation of the Cortex XDR agent.

An endpoint tag can be created after installation either from the Cortex XDR agent or from Cortex XSIAM.

### Add an endpoint tag as an installation parameter of the Cortex XDR agent's installer

Installer parameter: `run msiexec /i ... ENDPOINT_TAGS="Name1,Name2,Name3"`.

Cytool argument: `cytool endpoint_tags add "tag1 [,tag2,...,tagN]"`.

> **Note:** Tag names are case-sensitive.
>
> **Note:** In Windows and Mac, a tag name can contain spaces.
>
> **Note:** Linux does not support tag names with spaces as command-line arguments to the shell installer. Instead, tags can be set in the `/etc/panw/cortex.conf` configuration file, which supports all Linux installers.

### Add an endpoint tag after installation

#### From the machine where the Cortex XDR agent is installed:

1. Navigate to the Cytool folder location and open the CLI as an administrator.
2. Cytool argument: `cytool endpoint_tags add "tag1 [,tag2,...,tagN]"`.

> **Note:** **Note:**
>
> **Note:** Tag names are case-sensitive and can contain spaces.

#### From Cortex XSIAM (Server)

1. Navigate to **Inventory → Endpoints → All Endpoints**.
2. Select one or more endpoints, right-click, and select **Endpoint Control → Assign Endpoint Tags**.
3. Select **Add tag...** and choose one or more tags from the list of existing tags or begin typing a new tag name to **Create tag**.
4. (This step requires administrator permissions) To assign the tag to users or user groups, select **Add selected tags to Users or Groups**, and select the relevant **Users** and/or **User Groups**.

> **Note:** When SBAC is enabled, assigning tags may impact user permissions.

5. Click **Save**.
