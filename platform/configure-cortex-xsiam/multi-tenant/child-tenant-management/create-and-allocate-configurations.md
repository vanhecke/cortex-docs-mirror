# Create and allocate configurations
> Create and assign Cortex security action configurations to centrally manage issues, profiles, and allowlists for child tenants.
Applies to: XSIAM XDR
src: cortex-xsiam/configure-cortex-xsiam/multi-tenant/child-tenant-management/create-and-allocate-configurations, cortex-xdr/onboard-cortex-xdr/multi-tenant/child-tenant-management/create-and-allocate-configurations

To manage security actions on behalf of your child tenant, you need to first create and allocate an action configuration.

[only XSIAM]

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

[/only]

[only XDR]

1. Navigate to each of the following Cortex XDR pages and follow the detailed steps:
   * Incident Response → Incident Configuration → Alert Exclusions → **Alert Exclusions Configuration** panel
   * Incident Response → Incident Configuration → Starred Alerts → **Starred Alerts Configuration** panel
   * Endpoints → Policy Management → Prevention → Profiles → **Profile Configuration** panel
   * Incident Response → Response → Action Center → Currently Applied Actions → Block List/Allow List → **Allow List/Block List** configuration panel
   * Detection Rules → BIOC → **BIOC Rules Configuration** panel
   * Investigation → Exception Configuration → IOC/BIOC Suppression Rules → **IOC/BIOC Exceptions Configuration** panel
2. In the corresponding Configuration panel, **+ Create New** configuration.
3. Enter the configuration **Name** and **Description**.
4.  **Create**.

[/only]

    The new configuration appears in the **Configuration** pane.
5. Navigate to Settings → **Tenant Management**.
6. In the **Tenant Management** table, right-click a child tenant row and **Edit Configurations**.
7.  Assign the configuration you want to use to manage each of the security actions.

### Note
You can configure **Profiles** only as **Managed** or **Unmanaged**. All profiles you create are automatically cloned to your child tenants.

8.  **Update**.

    The **Tenant Management** table is updated with your assigned configurations.
