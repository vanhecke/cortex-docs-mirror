# Create and allocate configurations

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Multi-Tenant > Child tenant management > Create and allocate configurations
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/multi-tenant/child-tenant-management/create-and-allocate-configurations
Products: cortex-xsiam
Summary: Create and assign Cortex XSIAM security action configurations to centrally manage issues, profiles, and allowlists for child tenants.
To manage security actions on behalf of your child tenant, you need to first create and allocate an action configuration.

1. Navigate to each of the following Cortex XSIAM pages and follow the detailed steps:
   * Settings → Issue Exception and Exclusion → **All Issue Exception &** **Exclusion Rule** page.
   * Case & Issues → Case Configuration → Starred Issues → **Starred Issues** page.
   * Inventory → Endpoints → Policy Management → Prevention → Profiles → **Prevention Profiles** page.
   * Investigation & Response → Response → Action Center → Applied Actions → Block List/Allow List → **Allow List/Block List** page.
   * Detection & Threat Intel → Detection Rules → BIOC → **BIOC Rules** page.
   * Settings → Exception Configuration → IOC/BIOC Suppression Rules → **IOC/BIOC Exceptions** page.
2. On the corresponding page, add the relevant configuration.
3. Enter the configuration **Name** and **Description**.
4.  **Create**.

    The new configuration appears in the **Configuration** pane.
5. Navigate to Settings → **Tenant Management**.
6. In the **Tenant Management** table, right-click a child tenant row and **Edit Configurations**.
7.  Assign the configuration you want to use to manage each of the security actions.

    > **Note:**
> NoteYou can configure **Profiles** only as **Managed** or **Unmanaged**. All profiles you create are automatically cloned to your child tenants.

8.  **Update**.

    The **Tenant Management** table is updated with your assigned configurations.
