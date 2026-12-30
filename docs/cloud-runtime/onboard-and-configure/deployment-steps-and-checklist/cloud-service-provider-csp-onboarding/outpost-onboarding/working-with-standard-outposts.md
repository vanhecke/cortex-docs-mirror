# Working with standard outposts

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with standard outposts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-standard-outposts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-standard-outposts
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-standard-outposts
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Standard outposts are the recommended way to create dedicated set of infrastructure resources that extends the reach of Cortex Cloud into your environment.

Standard outposts are the recommended deployment path for most organizations. Cortex Cloud generates an infrastructure-as-code (IaC) template tailored to the values you enter in the outpost creation wizard, and you run that template in your CSP account to provision every resource the outpost needs, such as VPC or VNet, subnets, storage, secret vault, IAM roles or service accounts, scanner managed identities, and the trust relationship back to Cortex Cloud.

This approach gives you the fastest, most consistent path to coverage while keeping the number of manual steps low. Cortex owns the resource definitions, naming conventions, and network topology, while you own the CSP account they run in.

For AWS outposts, you can deploy with CloudFormation or Terraform. With CloudFormation, you can also launch the stack directly in the AWS Console from the wizard. For other CSPs, Cortex Cloud generates a Terraform template.

### What standard outposts include

A standard outpost deployment covers the full outpost lifecycle end to end:

* **Provisioning.** The Cortex Cloud-generated template creates all outpost infrastructure in your CSP account, including networking, storage, secret vault, IAM roles, scanner managed identities, and (for Azure) the Entra ID app registration and its federated identity credentials.
* **Trust establishment.** The template configures the trust relationship between your CSP account and Cortex Cloud automatically, using federated identity credentials rather than long-lived secrets.
* **Registration.** When the outpost template deployment completes, your cloud environment sends a registration callback to Cortex Cloud, and the outpost appears in **Connected** status.
* **Ongoing scanning.** After the outpost reaches **Connected**, Cortex schedules scans against the resources you onboard.

### Outpost deployment criteria

A standard outpost is suitable for your organization if the following conditions apply to your environment:

* Your organization is comfortable running a Cortex Cloud-generated template in your CSP account. For AWS, this is a CloudFormation or Terraform template. For other CSPs, this is a Terraform template.
* Default naming conventions, network topology, and resource configurations meet your governance requirements.
* You do not need to use your own VPC or VNet, or route egress through your own proxy.

> **Note:** **Notes**: Azure Entra ID app registration is supported even for standard outposts.

If a standard outpost does not meet your requirements, you can create a custom outpost. For details, see [Working with custom outposts](working-with-custom-outposts.md).

### What's next?

* [Create a standard outpost](working-with-standard-outposts/create-a-standard-outpost.md)
