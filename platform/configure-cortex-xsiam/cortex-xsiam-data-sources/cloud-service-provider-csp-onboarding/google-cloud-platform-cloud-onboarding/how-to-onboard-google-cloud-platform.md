# How to onboard Google Cloud Platform
> Follow the GCP onboarding wizard, and Cortex creates a custom authentication template to be applied in GCP.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-google-cloud-platform, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-google-cloud-platform, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-google-cloud-platform, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-google-cloud-platform, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-google-cloud-platform

[only XSIAM]

**Note:**
#### License type

This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Runtime Security or Cloud Posture Security add-ons.

For Cortex XSIAM NG SIEM, Cortex XSIAM Enterprise, and Cortex XSIAM Enterprise+ licenses, see [How to onboard GCP with foundational configuration](how-to-onboard-gcp-with-foundational-configuration.md).

[/only]

[only XDR]

[shared B0036]

[/only]

After completing the prerequisites, follow these instructions to onboard your Google Cloud Platform (GCP) environment to Cortex.

## Access the GCP onboarding wizard in Cortex:

1. In Cortex, select Settings → Data Sources & Integrations.
2. On the Data Sources & Integrations page, click + Add New.
3. On the Add Data Sources or Integrations page, search for Google Cloud Platform (GCP), then hover over it and click Add.

## Select the GCP environment

* In the GCP onboarding wizard, select the type of GCP environment:
  * **Government:** GCP Assured Workloads for compatibility with FedRAMP-certified tenants.
  * **Commercial:** (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.

## Select the scope

* Select the scope for this cloud instance:
  * **Organization:** (Default) A collection of GCP projects that are managed centrally.
  * **Folder:** A GCP folder can contain projects, folders, or a combination of both projects and folders.
  * **Project:** A specific GCP project.

## Choose the scan mode

* Specify the scanning infrastructure for your cloud instance by selecting one of the following scan modes:
  * **Cloud Scan:** (Recommended) Security scanning is performed in the Cortex cloud environment.
  *   **Scan with Outpost:** Security scanning is performed on infrastructure deployed to a cloud account owned by you. If you select this option, choose the outpost account to use for this instance.

#### Note
Scanning with an outpost may require additional GCP permissions and may incur additional CSP costs.

## Configure advanced settings (optional)

*   Click **Show advanced settings** to define the following advanced settings:

    * **Instance Name:** Enter a unique instance name or leave it empty to be automatically populated. The automatic naming convention is ``GCP- or `GCP-`<organizationID>``. Cortex does not prevent you from reusing instance names, but it is best practice to use a unique name for every cloud instance.
    * **Deployment Method:** Select whether you want to onboard with a Cortex-generated IaC template or to perform a manual deployment:
      * **Infrastructure as Code:** (Recommended) Automatically provisions all required cloud resources and permissions using an IaC template.
      * **Manual:** Select this option if your organization requires manual provisioning to meet internal security and compliance policies. If you choose to onboard manually, follow the [manual onboarding instructions](../../../../readme~k8s.md).
    *   **Environment Scanning:** Turns active scanning for this environment on or off. Environment scanning is available for all cloud service providers and all scope types. When you onboard an environment with environment scanning turned off, Cortex creates the cloud instance and you can deploy the template to grant permissions, but Cortex doesn't run permission checks, project discovery, asset discovery, or security capability scans for the instance. Turning off environment scanning also turns off **Agentless Disk Scanning** and **Data Security Scanning**. The cloud instance shows a **Connected** status, and its security capabilities show a **Disabled** status. Use this option to grant permissions first and start scanning later, for example during a phased rollout.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

        * **Discovery scope:** Use these settings to fine-tune your GCP scope. For more details, see [Apply region or account filters](../../../cortex-xsiam-data-sources.md).
          * **Modify Scope by Folder/Project:** If you selected an organization or folder as the scope, you can modify the scope by including or excluding specific folders or projects.
          * **Modify Scope by Regions:** You can modify the scope by including or excluding specific regions. If you selected a Government environment, standard GCP regions are displayed.
        * **Agentless Disk Scanning:** Turns agentless disk scanning on or off for this cloud instance. You can modify the scope by Folder/Project or by tags.
        * **Data Security Scanning:** Turns data security scanning on or off for this cloud instance. You can modify the scope by Folder/Project or by regions.

[/only]

[only DSPM]

        * **Discovery scope:** Use these settings to fine-tune your GCP scope. For more details, see Apply region or account filters.
          * **Modify Scope by Folder/Project:** If you selected an organization or folder as the scope, you can modify the scope by including or excluding specific folders or projects.
          * **Modify Scope by Regions:** You can modify the scope by including or excluding specific regions. If you selected a Government environment, standard GCP regions are displayed.
        * **Agentless Disk Scanning:** Turns agentless disk scanning on or off for this cloud instance. You can modify the scope by Folder/Project or by tags.
        * **Data Security Scanning:** Turns data security scanning on or off for this cloud instance. You can modify the scope by Folder/Project or by regions.

[/only]

        **Important:** After you turn on environment scanning, either during onboarding or later by editing the cloud instance, you can't turn it off again.

        **Note:** The scanning toggles control whether Cortex scans. To scan, the capability must also be provisioned under **Capability Provisioning**.

[only XSIAM CLOUD-PM]

    * **Capability Provisioning:** Choose which security capabilities you want to benefit from. Some security capabilities are enabled by default and can be modified. Adding security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see [Google Cloud Platform (GCP) provider permissions](google-cloud-platform-gcp-provider-permissions.md).
      * **Data security posture management:** An agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
      * **Registry scanning:** A container registry scanner that scans registry images for vulnerabilities, malware, and secrets. For more details, see [Configure registry scanning for cloud accounts](../../../../cloud-security/container-registry-scanning/configure-registry-scanning-for-cloud-accounts.md).
      * **Serverless functions scanning:** Implement serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
      * **Automation:** Use automation to pre-configure a list of integrations and associated commands to automate security issue responses. Commands can be utilized individually or as part of custom playbooks for issue remediation.
        * **Log Level:** (Optional - for Automation only) Configure the automation integration logging level. Possible values are:
          * Off (Default)
          * Debug
          * Verbose
      * **Agentless disk scanning:** (Recommended) Implement agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
    * **Cloud Tags:** Define tags and tag values to be added to any new resource created by Cortex in GCP. Note: The `managed_by = paloaltonetworks` tag is automatically added to all resources. This tag is mandatory. You cannot edit or remove this tag.
    * **Log Collection Configuration:** To maximize security coverage, include the collection of audit logs (GCP Pub/Sub). This may require additional cloud service provider permissions. For detailed information on the permissions required, see [Google Cloud Platform (GCP) provider permissions](google-cloud-platform-gcp-provider-permissions.md).
    *   Connect to GCP Workspace: Gain a comprehensive view of your Google Workspace identities and security. This provides you with detailed information on your users, groups, and organizational units, and collects security event logs to help you detect threats, improve your security posture, and meet compliance requirements.

[/only]

[only XDR]

    * **Capability Provisioning:** Choose which security capabilities you want to benefit from. Some security capabilities are enabled by default and can be modified. Adding security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see [Google Cloud Platform (GCP) provider permissions](google-cloud-platform-gcp-provider-permissions.md).
      * **Data security posture management:** An agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
      * **Registry scanning:** A container registry scanner that scans registry images for vulnerabilities, malware, and secrets. For more details, see Configure registry scanning for cloud accounts.
      * **Serverless functions scanning:** Implement serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
      * **Automation:** Use automation to pre-configure a list of integrations and associated commands to automate security issue responses. Commands can be utilized individually or as part of custom playbooks for issue remediation.
        * **Log Level:** (Optional - for Automation only) Configure the automation integration logging level. Possible values are:
          * Off (Default)
          * Debug
          * Verbose
      * **Agentless disk scanning:** (Recommended) Implement agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
    * **Cloud Tags:** Define tags and tag values to be added to any new resource created by Cortex XDR in GCP. Note: The `managed_by = paloaltonetworks` tag is automatically added to all resources. This tag is mandatory. You cannot edit or remove this tag.
    * **Log Collection Configuration:** To maximize security coverage, include the collection of audit logs (GCP Pub/Sub). This may require additional cloud service provider permissions. For detailed information on the permissions required, see [Google Cloud Platform (GCP) provider permissions](google-cloud-platform-gcp-provider-permissions.md).
    *   Connect to GCP Workspace: Gain a comprehensive view of your Google Workspace identities and security. This provides you with detailed information on your users, groups, and organizational units, and collects security event logs to help you detect threats, improve your security posture, and meet compliance requirements.

[/only]

[only CLOUD-RT]

    * **Capability Provisioning:** Choose which security capabilities you want to benefit from. Some security capabilities are enabled by default and can be modified. Adding security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see [Google Cloud Platform (GCP) provider permissions](google-cloud-platform-gcp-provider-permissions.md).
      * **Data security posture management:** An agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
      * **Registry scanning:** A container registry scanner that scans registry images for vulnerabilities, malware, and secrets. For more details, see [Configure registry scanning for cloud accounts](../../../../cloud-security/container-registry-scanning/configure-registry-scanning-for-cloud-accounts.md).
      * **Serverless functions scanning:** Implement serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
      * **Automation:** Use automation to pre-configure a list of integrations and associated commands to automate security issue responses. Commands can be utilized individually or as part of custom playbooks for issue remediation.
        * **Log Level:** (Optional - for Automation only) Configure the automation integration logging level. Possible values are:
          * Off (Default)
          * Debug
          * Verbose
      * **Agentless disk scanning:** (Recommended) Implement agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
    * **Cloud Tags:** Define tags and tag values to be added to any new resource created by Cortex Cloud in GCP. Note: The `managed_by = paloaltonetworks` tag is automatically added to all resources. This tag is mandatory. You cannot edit or remove this tag.
    * **Log Collection Configuration:** To maximize security coverage, include the collection of audit logs (GCP Pub/Sub). This may require additional cloud service provider permissions. For detailed information on the permissions required, see [Log Collection permissions](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection.md).
    *   Connect to GCP Workspace: Gain a comprehensive view of your Google Workspace identities and security. This provides you with detailed information on your users, groups, and organizational units, and collects security event logs to help you detect threats, improve your security posture, and meet compliance requirements.

[/only]

[only DSPM]

    * **Capability Provisioning:** Choose which security capabilities you want to benefit from. Some security capabilities are enabled by default and can be modified. Adding security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see [Google Cloud Platform (GCP) provider permissions](google-cloud-platform-gcp-provider-permissions.md).
      * **Data security posture management:** An agentless data security scanner that discovers, classifies, protects, and governs sensitive data.
      * **Registry scanning:** A container registry scanner that scans registry images for vulnerabilities, malware, and secrets.
      * **Serverless functions scanning:** Implement serverless scanning to detect and remediate vulnerabilities within serverless functions during the development lifecycle. Seamless integration into CI/CD pipelines enables automated security scans for a continuously secure pre-production environment.
      * **Automation:** Use automation to pre-configure a list of integrations and associated commands to automate security issue responses. Commands can be utilized individually or as part of custom playbooks for issue remediation.
        * **Log Level:** (Optional - for Automation only) Configure the automation integration logging level. Possible values are:
          * Off (Default)
          * Debug
          * Verbose
      * **Agentless disk scanning:** (Recommended) Implement agentless disk scanning to remotely detect and remediate vulnerabilities during the development lifecycle.
    * **Cloud Tags:** Define tags and tag values to be added to any new resource created by Cortex Cloud in GCP. Note: The `managed_by = paloaltonetworks` tag is automatically added to all resources. This tag is mandatory. You cannot edit or remove this tag.
    * **Log Collection Configuration:** To maximize security coverage, include the collection of audit logs (GCP Pub/Sub). This may require additional cloud service provider permissions. For detailed information on the permissions required, see [Log Collection permissions](../../../../onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection.md).
    *   Connect to GCP Workspace: Gain a comprehensive view of your Google Workspace identities and security. This provides you with detailed information on your users, groups, and organizational units, and collects security event logs to help you detect threats, improve your security posture, and meet compliance requirements.

[/only]

#### Note
If you want to connect to your GCP Workspace, you must first complete onboarding with the option disabled. Once the GCP cloud instance is created, perform the steps detailed in [Connect Google Workspace with your GCP cloud instance](connect-google-workspace-with-your-gcp-cloud-instance.md).

    * **Upload unknown files to WildFire:** Use this option to upload unknown files scanned during registry image scans to WildFire for detonation analysis. This option expands malware detection by allowing WildFire to analyze new samples found in your registry images. When a detonation result returns a malicious verdict, the system re-evaluates the relevant registry image and creates a malware finding.

#### Notes

- The file types sent for WildFire analysis depend on the platform type. WildFire accepts files up to 300 MB in size.

- This setting applies only to registry image scans and is enabled by default for new GCP instances. For existing instances, this setting is disabled by default to preserve the current behavior. You can enable it at any time by editing the instance configuration.

- Your cloud provider may charge standard outbound data transfer (egress) fees when scanning with an [Outpost](../outpost-onboarding.md).

## Save the configuration and download the template

1.  Click Save. Cortex generates a Terraform authentication template based on the settings you configured in the GCP onboarding wizard. Cortex creates an instance in the pending state. For details on pending instances, see [Pending cloud instances](../pending-cloud-instances.md).

    If you turned off **Environment Scanning**, Cortex doesn't scan the cloud instance until you turn on scanning. For more information, see Edit your onboarded CSP configuration.
2.  Click Download Terraform to download the template file and then click Close.

    The Terraform authentication template is reusable and can be applied as many times as you want to create new instances with the settings you defined in the GCP onboarding wizard. The Terraform authentication template is valid for seven days from when it was created.

**Next step:** Deploy the Terraform authentication template in GCP.
