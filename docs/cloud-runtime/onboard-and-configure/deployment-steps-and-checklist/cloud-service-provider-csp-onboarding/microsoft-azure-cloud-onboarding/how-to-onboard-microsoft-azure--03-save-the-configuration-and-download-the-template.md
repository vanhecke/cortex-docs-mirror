# How to onboard Microsoft Azure

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > How to onboard Microsoft Azure
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/how-to-onboard-microsoft-azure
Products: cortex-cloud-runtime, cortex-cloud
Summary: Follow the Azure onboarding wizard, and Cortex creates a custom authentication template to be executed in Azure.
Part: 3 of 3
## Save the configuration and download the template

1.  Click **Save**. Cortex Cloud generates a Terraform or ARM authentication template based on the settings you configured in the Microsoft Azure onboarding wizard. Cortex Cloud creates an instance in the pending state. Pending cloud instances are automatically deleted after 30 days. For template validity and pending-instance actions, see [Pending cloud instances](../pending-cloud-instances.md).

    If you turned off **Environment Scanning**, Cortex Cloud doesn't scan the cloud instance until you turn on scanning. For more information, see [Edit your onboarded CSP configuration](../edit-your-onboarded-csp-configuration.md).
2.  Download the authentication template:

    * For onboarding Azure tenants and management groups, click one of the following:
      *   **Download Terraform** to download a Terraform file and proceed to [Finalize onboarding by applying the Terraform template's configuration](finalize-microsoft-azure-onboarding-by-executing-the-authentication-template.md).

          To onboard all subscriptions within a management group or tenant, our authentication template uses Azure Resource Management (ARM) templates internally. The ARM templates are encoded with base64 and located inside the `template_params.tfvars` file as the `policy_template` variable.
      * **Azure Resource Manager** to download a `tar.gz` file and proceed to [Finalize onboarding of tenants and management groups by deploying the Microsoft Azure Resource Manager (ARM) template](finalize-microsoft-azure-onboarding-by-executing-the-authentication-template.md).
    * For onboarding Azure subscriptions, click one of the following:
      * Download Terraform to download a Terraform file and proceed to [Finalize onboarding by applying the Terraform template's configuration](finalize-microsoft-azure-onboarding-by-executing-the-authentication-template.md).
      * Azure Resource Manager to download a JSON file and proceed to [Finalize onboarding of subscriptions by deploying the Microsoft Azure Resource Manager (ARM) template](finalize-microsoft-azure-onboarding-by-executing-the-authentication-template.md).

    The authentication template is reusable and can be executed as many times as you want to create new cloud instances with the settings you defined in the Microsoft Azure onboarding wizard. The Terraform authentication template is valid for seven days from when it was created.
3. Click **Close**.
