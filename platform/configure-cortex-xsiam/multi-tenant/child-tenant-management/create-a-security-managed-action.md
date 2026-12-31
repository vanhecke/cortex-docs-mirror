# Create a security managed action
> Create Cortex XSIAM managed security actions for child tenants, including issues exclusions, starred isses, and endpoint profiles.
Applies to: XSIAM
Other versions: XDR `../../../onboard-cortex-xdr/multi-tenant/child-tenant-management/create-a-security-managed-action.md`
src: cortex-xsiam/configure-cortex-xsiam/multi-tenant/child-tenant-management/create-a-security-managed-action

After you have created and assigned a configuration for each of your child tenant’s security actions, you can define the specific managed action on behalf of the child tenant.

1. Navigate to each of the following Cortex XSIAM pages and follow the detailed steps:
   * Settings → Issue Exception and Exclusion → **All Issue Exception &** **Exclusion Rule** page.
   * Case & Issues → Case Configuration → Starred Issues → **Starred Issues** page.
   * Inventory → Endpoints → Policy Management → Prevention → Profiles → **Prevention Profiles** page.
   * Investigation & Response → Response → Action Center → Applied Actions → Block List/Allow List → **Allow List/Block List** page.
   * Detection & Threat Intel → Detection Rules → BIOC → **BIOC Rules** page.
   * Settings → Exception Configuration → IOC/BIOC Suppression Rules → **IOC/BIOC Exceptions** page.
2.  In the corresponding **Configuration** panel, select the [action configuration](create-and-allocate-configurations.md) you created and allocated to your child tenant.

    The corresponding security action **Table** displays the actions managing the child tenant.
3. Depending on the security action, select:
   * Add an exclusion to create an issue exclusion.
   * Add a starring configuration to create a starred issue inclusion.
   *   Add a new profile to create a new endpoint profile.

       Profiles you create are automatically cloned to your child tenants.

   * Add a BIOC rule to create a BIOC rule.
   * Add an exception to create an IOC/BIOC exception.
   * Add a has to create an allow list or block list entry.
