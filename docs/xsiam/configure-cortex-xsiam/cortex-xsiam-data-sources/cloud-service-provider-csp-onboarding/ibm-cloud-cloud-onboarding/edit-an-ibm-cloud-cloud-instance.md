# Edit an IBM Cloud cloud instance

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > Edit an IBM Cloud cloud instance
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/edit-an-ibm-cloud-cloud-instance
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/edit-an-ibm-cloud-cloud-instance
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/edit-an-ibm-cloud-cloud-instance
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/edit-an-ibm-cloud-cloud-instance
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Edit the settings of an IBM Cloud cloud instance in Cortex XSIAM, and apply the edits that require an updated Terraform template.

After you onboard an IBM Cloud account, you can change the instance name, the regions in scope, and the tags. Some edits take effect as soon as you save them. Other edits change resources in your IBM Cloud account, so you run an updated Terraform template and then apply the edit manually in Cortex XSIAM.

## Edits that require a Terraform run

When you save an edit, Cortex XSIAM determines whether it requires an updated Terraform template.

| Edit | Requires a Terraform run | Reason |
| --- | --- | --- |
| Instance name | No | The name is stored only in Cortex XSIAM. |
| Regions (**Modify Scope by Regions**) | No | The region scope controls only which regions Cortex XSIAM scans. |
| Cloud tags | Yes | Terraform updates the tags on the service ID in your IBM Cloud account. |
| API key | Yes | Only Terraform can create a new API key. See [Rotate the IBM Cloud API key](rotate-the-ibm-cloud-api-key.md). |

If one edit includes a tags change and other changes, the whole edit requires a Terraform run.

## Edit the cloud instance

Change the settings of the cloud instance in Cortex XSIAM.

1. In Cortex XSIAM, select **Settings → Data Sources & Integrations**, and then open the **IBM Cloud** cloud instances.
2. Right-click the cloud instance and select **Configuration**.
3. Make your changes. The edit form has the following fields:
   * **Scope:** Read-only. IBM Cloud supports Account scope only.
   * **Instance Name:** Editable.
   * **Account ID:** Read-only. To monitor a different IBM Cloud account, onboard a new cloud instance.
   * **API Key:** Turn on to rotate the API key. For the full procedure, see [Rotate the IBM Cloud API key](rotate-the-ibm-cloud-api-key.md).
   * **Show advanced settings:** Edit **Scope Modifications** and **Cloud Tags**.
4. Click **Save**.
   * If the edit doesn't require a Terraform run, Cortex XSIAM applies it immediately, and you're done.
   * If the edit requires a Terraform run, Cortex XSIAM generates an updated Terraform template, and the cloud instance shows pending changes. Click **Download Terraform**, and then apply the edit.

## Apply a tags edit

Run the updated template in the same directory as the original deployment, so Terraform uses the existing state file. Then apply the edit in Cortex XSIAM.

1.  Navigate to the original Terraform directory and extract the updated template files there. Overwrite the existing template files, but keep the Terraform state file.

    ```bash
    cd ~/terraform/ibm-cloud-connector-1
    tar -xzvf <your_updated_template>.tar.gz
    ```
2.  Set your IBM Cloud administrator API key as an environment variable:

    ```bash
    export IC_API_KEY="<your IBM Cloud administrator API key>"
    ```
3.  Apply the updated configuration:

    ```bash
    terraform init
    terraform apply --var-file=template_params.tfvars
    ```
4. Review the plan, and then enter `yes` to approve it. A tags edit changes only the tags resource (`ibm_resource_tag`) on the service ID. It doesn't create, replace, or destroy any API key, custom role, or access policy. The `api_key` output is empty, because a tags edit doesn't create a key.
5. In Cortex XSIAM, on the **Cloud Instances** page, right-click the cloud instance and select **Manually apply edit**.
6. Leave the masked value in the **API Key** field. The **IBM Cloud Account ID** and **Service ID** fields are read-only.
7. Click **Connect**. The cloud instance exits the pending changes state.

> **Warning:** **Important:** Terraform can show the previous `api_key` value in clear text in the plan and apply output. Don't share, log, or paste Terraform output without removing the key.

## Cancel a pending edit

If you saved an edit but you don't want to apply it, revoke the pending changes. On the **Cloud Instances** page, click the **Configuration** pencil icon for the cloud instance, and under **Manage unsaved changes**, select **Revoke pending changes**. For more information, see [Edit your onboarded CSP configuration](../edit-your-onboarded-csp-configuration.md).

If you already ran the updated template, complete the edit with **Manually apply edit** instead of revoking it.
