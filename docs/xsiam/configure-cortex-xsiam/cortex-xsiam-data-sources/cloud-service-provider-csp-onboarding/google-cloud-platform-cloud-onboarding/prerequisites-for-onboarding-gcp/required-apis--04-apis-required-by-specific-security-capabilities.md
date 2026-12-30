# Required APIs

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Prerequisites for onboarding GCP > Required APIs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Part: 4 of 4


#### APIs required by specific security capabilities

If you enable any of the following Cortex XSIAM capabilities, the listed APIs must be enabled on every scanned project that holds the relevant resources. These are in addition to the core APIs, not a replacement for them.

| Capability | APIs required on scanned projects |
| --- | --- |
| Agentless Disk Scanning | `compute.googleapis.com` |
| Automation (see note below) | `compute.googleapis.com`, `container.googleapis.com`, `storage.googleapis.com`, `bigquery.googleapis.com`, `cloudkms.googleapis.com`, `cloudfunctions.googleapis.com` |
| Data Security Posture Management (DSPM) | `bigquery.googleapis.com`, `bigtableadmin.googleapis.com`, `sqladmin.googleapis.com`, `storage.googleapis.com` |
| Registry Scanning | `artifactregistry.googleapis.com` |
| Serverless Scanning | `cloudfunctions.googleapis.com`, `storage.googleapis.com` |

> **Note:** **Note:** Unlike the other rows in this table, the Automation APIs must be enabled on every scanned project, not only on projects that already run the corresponding GCP service. Automation performs remediation actions, such as updating a firewall rule or revoking a storage bucket policy, directly against the resource's own project, so that project needs the relevant API enabled regardless of whether Cortex XSIAM discovered the resource through it. `cloudasset.googleapis.com`, `cloudresourcemanager.googleapis.com`, `serviceusage.googleapis.com`, and `iam.googleapis.com` are already required everywhere as Core APIs, so they are not repeated here.

#### Enable the APIs on the service account project [](#enable-the-apis-on-the-service-account-project)

Run the following against the project that hosts the Cortex XSIAM service account:

```bash
gcloud services enable \
  cloudasset.googleapis.com \
  cloudresourcemanager.googleapis.com \
  serviceusage.googleapis.com \
  iam.googleapis.com \
  logging.googleapis.com \
  pubsub.googleapis.com \
  storage.googleapis.com \
  --project <SERVICE_ACCOUNT_PROJECT_ID>
```

#### Enable the core APIs on every scanned project [](#enable-the-core-apis-on-every-scanned-project)

For an organization or folder onboarding, repeat the core API enablement across every project in scope:

```bash
for PROJECT in $(gcloud projects list --format="value(projectId)"); do
  gcloud services enable \
    cloudasset.googleapis.com \
    cloudresourcemanager.googleapis.com \
    serviceusage.googleapis.com \
    iam.googleapis.com \
    --project "$PROJECT"
done
```

Note: `gcloud projects list` returns every project your credentials can see. Filter the list to match the organization or folder you are onboarding if your access spans more than one scope.

#### Verify what is enabled [](#verify-what-is-enabled)

Confirm the result on any individual project:

```bash
gcloud services list --enabled --project <PROJECT_ID>
```

To find projects that are still missing the Cloud Asset API, which is the most common gap after an organization onboarding:

```bash
for PROJECT in $(gcloud projects list --format="value(projectId)"); do
  if ! gcloud services list --enabled --project "$PROJECT" \
       --filter="config.name:cloudasset.googleapis.com" --format="value(config.name)" | grep -q .; then
    echo "Missing cloudasset.googleapis.com: $PROJECT"
  fi
done
```
### Ongoing maintenance [](#ongoing-maintenance)

New projects created inside an onboarded organization or folder do not inherit enabled APIs. Each newly created project starts with the core APIs disabled, and its assets stay invisible to Cortex XSIAM until you enable them.

If your organization creates projects regularly, enforce API enablement as part of your project provisioning process, for example through a project factory Terraform module, Config Controller, or another bootstrap mechanism that enables the core APIs on every new project.
