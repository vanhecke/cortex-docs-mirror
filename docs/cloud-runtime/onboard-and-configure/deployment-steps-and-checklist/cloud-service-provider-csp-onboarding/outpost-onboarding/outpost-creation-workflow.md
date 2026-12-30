# Outpost creation workflow

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Outpost onboarding > Outpost creation workflow
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-creation-workflow
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-creation-workflow
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-creation-workflow
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn about the creation process for an outposts, which facilitate security scanning performed on infrastructure in a cloud account owned by you.

This page describes the overall flow for creating outposts for different CSPs.

> **Note:** **Important**: While outposts provide maximum control over the scanning environment, cloud scan mode is the recommended default for most organizations. For details, see [When to choose outpost scan](outpost-fundamentals-and-planning.md).

Creating an outpost comprises the following phases:

### Phase 1: Planning

Determine if an outpost infrastructure meets your security needs.

Review [Outpost fundamentals and planning](outpost-fundamentals-and-planning.md) to determine your outpost configuration.

### Phase 2: Creating the outpost

Create your outpost by running the outpost creation wizard in Cortex Cloud. The wizard generates an outpost authentication template that establishes trust with the CSP and grants the necessary permissions to Cortex Cloud.

For AWS, you choose to deploy with CloudFormation or Terraform. For other CSPs, the wizard generates a Terraform template.

At this stage, the outpost is not yet deployed.

### Phase 3: Deploying the outpost

Deploy your outpost by executing the template in the CSP. For AWS with CloudFormation, you can launch the stack directly in the AWS Console from the wizard and track the deployment status in the wizard.

At this stage, the outpost is in **Connected** status.

### Phase 4: Onboarding the CSP

Run (or resume) the CSP onboarding wizard in Cortex to generate an authentication template for the relevant CSP.

* [Onboard Amazon Web Services (AWS)](../amazon-web-services-cloud-onboarding/onboard-amazon-web-services.md)
* [Onboard Microsoft Azure](../microsoft-azure-cloud-onboarding/onboard-microsoft-azure.md)
* [Onboard Google Cloud Platform (GCP)](../google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md)

Execute the authentication template in the CSP to onboard and ingest its data sources, using the outpost you created.

At this stage, the outpost is in **Connected** status.
