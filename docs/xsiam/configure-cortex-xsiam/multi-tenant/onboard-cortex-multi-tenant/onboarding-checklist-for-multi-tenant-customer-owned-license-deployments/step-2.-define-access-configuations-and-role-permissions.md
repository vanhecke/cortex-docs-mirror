# Step 2. Define access configuations and role permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Multi-Tenant > Onboard Cortex multi-tenant > Onboarding checklist for multi-tenant customer-owned license deployments > Step 2. Define access configuations and role permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/multi-tenant/onboard-cortex-multi-tenant/onboarding-checklist-for-multi-tenant-customer-owned-license-deployments/step-2.-define-access-configuations-and-role-permissions
Products: cortex-xsiam
Summary: Configure Customer Support Portal access and Cortex Gateway roles for manual parent-child tenant pairing in Cortex XSIAM.
To set up manual pairing in a customer-owned license multi-tenant deployment, after the parent and child Cortex XSIAM tenants are activated, you must define correct access configuration in the Customer Support Portal (CSP) and role permissions in Cortex Gateway.

The following table describes the access configurations and role permissions needed:

| Tenant | Application | Action |
| --- | --- | --- |
| Parent | Customer Support Portal (CSP) Account | Ensure the parent user name has Super User role permissions. |
| Cortex Gateway | Ensure the user name added to the child tenant’s CSP account has Admin role permissions on the parent Cortex XSIAM instance. |  |
| Child | Customer Support Portal (CSP) Account | Add the user name from the parent tenant who is initiating the parent-child pairing and ensure the user name has Super User role permissions. |
| Gateway | Provide the user name added in CSP with Admin role permissions to access the child Cortex XSIAM instance. |  |
