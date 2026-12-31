# Child tenant management
> Track, manage, and investigate child tenant data from the parent tenant.
Applies to: XDR
Other versions: XSIAM `../../configure-cortex-xsiam/multi-tenant/child-tenant-management.md`
src: cortex-xdr/onboard-cortex-xdr/multi-tenant/child-tenant-management

You can manage, track, and investigate child tenant data from the parent tenant.

**Manage a child tenant**

Multi-tenancy enables you to view and investigate Cortex XDR data of a child tenant, and initiate security actions on their behalf.

In your Cortex XDR management console, you have access to view the following pages:

* Incidents
* Alerts
* XQL Search
* Query Center and Results
* Causality View
* Timeline View

To initiate security actions on your child tenant, you need to create a **Configuration**. Security actions are managed by configurations you create in Cortex XDR and then assign to each of the child tenants. Each action requires its own configuration and allocation to a child tenant.

**Note:**
Once a configuration is created Cortex XDR resets the child tenant data and synchronizes the security actions configured in the parent tenant.

You can create configuration for the following actions:

* BIOC Rules & Exceptions
* Starred Alerts Policies
* Alert Exclusions
* Profiles
* Allow/Block Lists
