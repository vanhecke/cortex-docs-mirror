# Cloud Instance Management

Path: Cortex Cloud APIs > Cloud Onboarding > Cloud Instance Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/cloud-instance-management
Part: 2 of 6
## Create a cloud onboarding integration template

> Create a template to facilitate the seamless setup of CSP data in Cortex.\
> Define the scope and specify the scan mode. For full control of the setup, you can use the advanced settings. Based on the onboarding settings, Cortex generates an authentication template to establish trust to the CSP and grant permissions to Cortex. Cortex Cloud creates an instance in *pending* state.\
> The API returns a link to download the template from the Cortex tenant.\
> \
> **Note:** If the template execution in the CSP fails, there is currently no manual execution of the template by API. You must perform manual execution in the UI.\
> \
> For scope modifications, the parameters are CSP-specific. For AWS, Alibaba Cloud, and IBM Cloud, use `accounts`, for GCP, use `projects`, for Azure, use `subscriptions`, and for OCI, use `compartments`.\
> \
> **CSP-specific requirements:**\
> \
> - `collection_configuration` is required for AWS, Azure, GCP, and OCI. Don't provide it for Alibaba Cloud or IBM Cloud.\
> - `additional_capabilities` is required for AWS, Azure, GCP, and OCI, and optional for Alibaba Cloud and IBM Cloud.\
> - **IBM Cloud:** Supports the `ACCOUNT` scope and `MANAGED` scan mode only, with no additional security capabilities. The IBM Cloud Terraform template doesn't send its outputs back to Cortex. After you deploy it, complete onboarding with `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` and `POST /public_api/v1/cloud_onboarding/create_custom_connector`.\
> - **GCP `GOV`:** Supports cloud scan (`MANAGED`) and outpost scan (`OUTPOST`). For outpost scan, set `scan_env_id` to the ID of a GCP outpost created with `cloud_partition` set to `GOV`.\
> \
> **Onboard-only mode:** To onboard the instance without turning on environment scanning, set `scope_modifications.onboard_only_mode` to `true`. Start scanning later with `POST /public_api/v1/cloud_onboarding/edit_instance`.\
> \
> **Required license:** Cortex Cloud Posture Management

