# Outpost onboarding
> Learn about outposts, which are a dedicated set of infrastructure resources that extends the reach of Cortex into your environment.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding

[only XSIAM]

**Note:**
**License type**: This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM product that has the Cloud Runtime Security add-on.

[/only]

[only XDR]

[shared B0036]

[/only]

An outpost is a dedicated set of infrastructure resources that extends the reach of Cortex into your environment. It serves as a secure, localized point for scanning assets across cloud providers and on-premises workloads.

By establishing a trusted relationship between Palo Alto Networks and your environment, the outpost allows for deep security analysis, such as identifying vulnerabilities or classifying sensitive data, while ensuring that your live workloads remain unaffected. This architecture helps you maintain strict data residency and compliance by performing scans locally within a demarcated area of your network.

**Warning:**
**Important**: Outpost scan is an alternative to the recommended standard cloud scan. Cloud scan is recommended because it is fully managed by Palo Alto Networks and incurs minimal compute costs for your organization. Outpost scan is an advanced deployment model reserved for specific data residency or architectural requirements.

Basic, standard outposts are the recommended deployment path for most organizations. Cortex generates an infrastructure-as-code (IaC) template tailored to the values you enter in the outpost creation wizard, and you run that template in your CSP account to provision every resource the outpost needs, such as VPC or VNet, subnets, storage, secret vault, IAM roles or service accounts, scanner managed identities, and the trust relationship back to Cortex.

This approach gives you the fastest, most consistent path to coverage while keeping the number of manual steps low. Cortex owns the resource definitions, naming conventions, and network topology, and you own the CSP account they run in.

For AWS outposts, you can deploy with CloudFormation or Terraform. With CloudFormation, you can also launch the stack directly in the AWS Console from the wizard. For other CSPs, Cortex generates a Terraform template.

### What outposts include

A standard outpost deployment covers the full outpost lifecycle end to end:

* **Provisioning.** The Cortex-generated template creates all outpost infrastructure in your CSP account, including networking, storage, secret vault, IAM roles, scanner managed identities, and optionally, for Azure, the Entra ID app registration and its federated identity credentials.
* **Trust establishment.** The template configures the trust relationship between your CSP account and Cortex automatically, using federated identity credentials rather than long-lived secrets.
* **Registration.** When the outpost template deployment completes, your cloud environment sends a registration callback to Cortex, and the outpost appears in **Connected** status.
* **Ongoing scanning.** After the outpost reaches **Connected**, Cortex schedules scans against the resources you onboard.

#### **What's Next?**

* [Review outpost fundamentals](outpost-onboarding/outpost-fundamentals-and-planning.md)
* Plan your outpost
* [Create your outpost](outpost-onboarding/outpost-creation-workflow.md)
