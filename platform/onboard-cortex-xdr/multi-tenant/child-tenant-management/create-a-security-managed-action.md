# Create a security managed action
> Create managed actions to apply security changes across child tenants.
Applies to: XDR
Other versions: XSIAM `../../../configure-cortex-xsiam/multi-tenant/child-tenant-management/create-a-security-managed-action.md`
src: cortex-xdr/onboard-cortex-xdr/multi-tenant/child-tenant-management/create-a-security-managed-action

After you have created and assigned a configuration for each of your child tenant’s security actions, you can define the specific managed action on behalf of the child tenant.

1. Navigate to each of the following Cortex XDR pages:
   * Investigation → Incident Management → Exclusions → **Alert Exclusions Configuration** panel
   * Investigation → Incident Management → Starred Alerts → **Starred Alerts Configuration** panel
   * Endpoints → Policy Management → Prevention → Profiles → **Profile Configuration** panel
   * Response → Action Center → Currently Applied Actions → Block List/Allow List → **Allow List/Block List** configuration panel
   * Detection Rules → BIOC → **BIOC Rules Configuration** panel
   * Investigation → Exception Configuration → IOC/BIOC Suppression Rules → **IOC/BIOC Exceptions Configuration** panel
2.  In the corresponding **Configuration** panel, select the [action configuration](../../../configure-cortex-xsiam/multi-tenant/child-tenant-management/create-and-allocate-configurations.md) you created and allocated to your child tenant.

    The corresponding security action **Table** displays the actions managing the child tenant.
3.  Depending on the security action, select:

    * **+ Add Exclusion** to create an Alert Exclusion.
    * **+ Add Starring Configuration** to create a starred alert inclusion.
    * **+ New Profile** to create a new endpoint profile.

    Profiles you create are automatically cloned to your child tenants.

    * **+ Add a BIOC rule** to create a BIOC rule.
    * **+ Add an exception** to create an IOC/BIOC exception.
    * **+ Add a hash** to create an allow list or block list entry.
