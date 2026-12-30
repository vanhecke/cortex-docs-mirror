# Manage configuration changes

Path: GCP Manual Onboarding > GCP Manual Onboarding Guide - Organization Scope > Manage configuration changes
Source: https://cortex-docs.paloaltonetworks.com/google-cloud-platform-manual-onboarding/readme/gcp-manual-onboarding-guide-organization-scope/manage-configuration-changes
Products: cortex-cloud
If you modify the GCP cloud instance configuration in Cortex after the initial setup, such as enabling or disabling security capabilities or audit log collection, your GCP environment will not automatically update. Because this is a manual onboarding deployment, any changes made within Cortex require corresponding manual updates within your GCP account.

* When enabling new capabilities: You must return to GCP to provision the additional resources, policies, or permissions required to support that specific feature.
* When disabling capabilities: To maintain a secure and minimalist cloud footprint, you should manually remove or revoke the specific GCP resources and permissions associated with that deactivated feature.

Always ensure your GCP permissions and resource deployments mirror your active Cortex configuration to prevent integration gaps or unnecessary permission exposure.
