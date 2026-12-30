# Plan and prepare

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Plan and prepare
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/plan-and-prepare
Products: cortex-xsiam, onboarding
Summary: Plan your Cortex XSIAM deployment, including storage, region, licensing, XDR agents, data sources, and user roles.
This stage includes how to plan and prepare the Cortex XSIAM environment.

> **Note:** ### Note
>
> **Note:** This topic does not include any specific Cloud Security requirements. If you have a Cortex XSIAM Premium license or another XSIAM license with Cloud Posture Security/Runtime addons, you should also plan and prepare Cloud Posture Security and Runtime during or after completing this stage. For more information about Cloud Security onboarding, see [Cloud service provider onboarding](../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding.md).

Before you get started with Cortex XSIAM, consider the following:

**Determine the required Log storage**
- Details: ✅ Determine the amount of log storage you need for your Cortex XSIAM deployment. Discuss with your partner or sales representative to determine whether to purchase additional storage within the Cortex XSIAM tenant.
- See More: [Data storage lifecycle](../learn-about-cortex-xsiam/cortex-xsiam-product-licenses/data-storage-lifecycle.md)

**Determine the deployment region**
- Details: ✅ Determine the region you want to host Cortex XSIAM and any associated services, such as the Directory Sync Service. If you plan to stream data from a Strata Logging Service instance, it must be in the same region as Cortex XSIAM.
- See More: [Cortex XSIAM supported regions](deployment-steps/activate-cortex-xsiam.md)

**Review your license and add-ons**
- Details: ✅ Review your Cortex XSIAM license and consider the addons for your use case, such as Advanced Email Security and Exposure management for complete security protection.
- See More: [Cortex XSIAM product licenses](../learn-about-cortex-xsiam/cortex-xsiam-product-licenses.md)

**Plan the XDR Agent deployment**
- Details: ✅ The XDR Agent is installed on endpoints for protection and extended detection and response (XDR). The data is collected into the Cortex XSIAM tenant.
- See More: 
> **Note:**
> The XDR agent is included with the Cortex XSIAM Premium and Enterprise licenses and any other XSIAM license with the Enterprise Runtime Security (XDR) add-on.
For Cortex XSIAM Premium or XSIAM licences with the Cloud Runtime Security add-on, the agent is also used to stop attacks running on workloads, including VMs, containers, Kubernetes, and serverless functions.
Consider the following:
✅ Determine the necessary bandwidth required to support the number of agents you plan to deploy.
✅ Verify endpoint operating systems and identify third-party security products to ensure they are compatible with Cortex XSIAM.
✅ Create a proof of concept (POC) that simulates your corporate production environment. After the successful completion of the initial POC, we recommend a phased rollout, which enables you to test the agent and its policies on a small scale before deploying them widely.
 | - [Endpoint protection](../protect-your-endpoints/endpoint-security/endpoint-protection.md)
- Supported XDR Agent operating systems
- [Plan your agent deployment](plan-and-prepare/plan-your-agent-deployment.md)
 |
| Consider the data sources to use   | ✅ Consider the data sources you want to initially ingest, such as Palo Alto Networks firewall/cloud logs, as they provide the most immediate security context and data for Cortex XSIAM's analytics.
In Cortex XSIAM, content is organized into content packs, which are either downloaded from the Data Sources catalog or from Marketplace. Start planning what content you require.
✅ Review the steps you need to take in your day-to-day SOC operations, and the required third-party tools/applications.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | [What are Cortex XSIAM data sources?](../configure-cortex-xsiam/cortex-xsiam-data-sources/what-are-cortex-xsiam-data-sources.md)                                                                                                                                                                                                                                           |
| Consider roles and permissions     | ✅ Review and plan roles using Role-Based Access Control (RBAC) for your security operations team. Consider user groups and start with the default roles.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | [Set up users and roles](deployment-steps/set-up-users-and-roles.md)                                                                                                                                                                                                                                                                                                       |
