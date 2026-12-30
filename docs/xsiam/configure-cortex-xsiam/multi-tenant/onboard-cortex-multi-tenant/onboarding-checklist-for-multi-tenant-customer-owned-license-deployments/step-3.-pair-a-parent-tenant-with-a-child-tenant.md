# Step 3. Pair a parent tenant with a child tenant

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Multi-Tenant > Onboard Cortex multi-tenant > Onboarding checklist for multi-tenant customer-owned license deployments > Step 3. Pair a parent tenant with a child tenant
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/multi-tenant/onboard-cortex-multi-tenant/onboarding-checklist-for-multi-tenant-customer-owned-license-deployments/step-3.-pair-a-parent-tenant-with-a-child-tenant
Products: cortex-xsiam
Summary: Pair Cortex XSIAM parent and child tenants in Tenant Management to centrally manage child tenant security configurations.
* After you set up the correct access configurations and role permissions, you should pair the parent tenant with the child tenants.

> **Note:** - Cortex provides parent-child pairing between tenants located in different geographical regions. To enable this capability, contact your support team.
> - Cortex provides pairing access control, a security model that gives child tenants control over access a paired parent tenant has into their environment. To enable this capability, contact your support team. For more information, see pairing-accesss-control.

### **Pairing a Parent and Child Tenant in Cortex XSIAM**

1.  Log in to the Cortex XSIAM tenant that has been assigned as the parent tenant and select Settings → Configurations → Tenant Management.

    The Tenant Management table displays:

    * Tenant Name: Name of the child tenant.
    * Pairing Status: State of a pairing request: Paired, Pending, Failed, Rejected.
    * Account Name: CSP account to which the child tenant is associated.
    * Last Sync: Timestamp of when the parent tenant last made contact with child tenant.
    * Managed Security Actions: A column for each security action with a status: Configuration name or Unmanaged. Unmanaged status means that a configuration for the security action has not yet been selected.
    * Region: Shows the region of the child tenant.

    > **Note:**
> This field is not enabled by default. To enable this, contact your support team.

2.  Click + Pair Tenant.

    You can pair tenants across different regions.
3.  In the Pair Tenant window, select the child tenant you want to pair.

    Child tenants are grouped according to:

    * Unpaired: Children that have not yet been paired and are available. If another parent has requested to pair with the child but the child has not yet agreed, the tenant will appear.
    * Paired: Children that have already been paired to this parent.
    * Paired with others: Children that have been paired with other parents.
    * Pending: Children with a pending pairing request.
4.  Pair the tenant.

    Cortex XSIAM then sends a Request for Pairing to the specified child tenant.
5. In the child tenant Cortex XSIAM console, a child tenant user with Admin role permissions needs to approve the pairing by navigating to Notifications [[image: notification-icon.png]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/zpngudZ5drlbO1Xgo0OgkA-5CAbsl8idaK8R43ZLhoTOw), locate the Request for Pairing notification, and selecting Approve.
6.  Verify the parent-child pairing.

    After pairing has been approved, in the child tenant’s Cortex XSIAM app, when navigating to a page managed by a parent configuration, the child user is notified by a flag who is managing their security.

    In the child tenant, pages that you manage appear with a read-only banner. Child tenant users cannot perform any actions from these pages, but can view the configurations you create on their behalf.
