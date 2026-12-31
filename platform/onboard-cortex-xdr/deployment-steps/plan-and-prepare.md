# Plan and prepare
> Learn more about deployment considerations and onboarding steps.
Applies to: XDR CLOUD-PM CLOUD-RT
Other versions: DSPM `../../onboard-and-configure/plan-and-prepare.md`; XSIAM `../../onboard-cortex-xsiam/plan-and-prepare.md`
src: cortex-xdr/onboard-cortex-xdr/deployment-steps/plan-and-prepare, cortex-cloud-posture-management/onboard-and-configure/plan-and-prepare, cortex-cloud-runtime-security/onboard-and-configure/plan-and-prepare

**Prepare for deployment**

Before you get started with Cortex, consider the following:

[only XDR]

* Determine the amount of log storage you need for your Cortex XDR deployment. Talk to your partner or sales representative to determine whether you must purchase additional storage within the Cortex XDR tenant.
* Determine the region in which you want to host Cortex XDR and any associated services, such as Directory Sync Service. If you plan to stream data from a Strata Logging Service instance, it must be in the same region as Cortex XDR. For more information, see [Cortex XDR supported regions](activate-cortex-xdr/cortex-xdr-supported-regions.md).
* For the Cortex XDR Pro per Endpoint license, determine the necessary bandwidth required to support the number of agents you plan to deploy. Allocate 1.2Mbps of bandwidth for every 1,000 agents. This requirement scales proportionally. For example, if you plan to have 100,000 agents, you will need to allocate 120Mbps of bandwidth.

[/only]

[only CLOUD-PM CLOUD-RT]

* Determine the amount of log storage you need for your Cortex deployment. Talk to your partner or sales representative to determine whether you must purchase additional storage within the Cortex tenant.
* Determine the region in which you want to host Cortex and any associated services, such as Directory Sync Service. If you plan to stream data from a Strata Logging Service instance, it must be in the same region as Cortex. For more information, see [Cortex supported regions](../../onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/cortex-cloud-supported-regions.md).

[/only]
