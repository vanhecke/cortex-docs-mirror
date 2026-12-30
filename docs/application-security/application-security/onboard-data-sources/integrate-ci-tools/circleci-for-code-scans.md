# CircleCI for code scans

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Integrate CI tools > CircleCI for code scans
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/integrate-ci-tools/circleci-for-code-scans
Products: cortex-cloud, appsec
Summary: Run automated code scans in CircleCI pipelines.
Integrate Cortex Cloud Application Security with your CircleCI system to allow dynamic, automated, and context-specific code scans across your codebase. This integration provides continuous scanning of your workflows, triggered by code changes or pipeline events, ensuring security checks are performed and issues are detected as early as possible.

Code scans are executed using the Cortex CLI, and include automated shift-left actions based on scan results.

> **Note:** ### Note
>
> **Note:** CircleCI onboarding offers both code and CI/CD scanning. A single integrated instance supports either code or CI scanning, but not both. If you require both code and CI scanning for your CircleCi environment, you must create two separate integrations, selecting the appropriate scanning type for each. To onboard CircleCI for CI/CD scans, refer to [CircleCI for CI/CD pipeline scans](../onboard-cicd-systems/circleci-for-cicd-pipeline-scans.md).

## Prerequisites

Before you begin:

* **User permissions**: Ensure the user performing the integration has permissions to edit pipeline configurations (such as YAML files) and manage secrets/credentials within the CI platform to store the Cortex Cloud API key securely

## Onboarding steps

1. On the Cortex Cloud console:
   1. Navigate to **Settings** → **Data Sources & Integrations** → **+ Add New**.
   2. **Enter CircleCI in the search bar** → **Hover over the displayed search result** → **Connect**.Search for and hover over **CircleCI** and click **Add**, or **Add Another Instance** if an instance is already onboarded.
2. On the **Select Integration** step of the CircleCI integration wizard, select **Code Scan** → **Next**.
3. On the **Add Environment Variables** step of the wizard.
   1.  Select Generate API key.

       The API key secret and API key ID values are generated and populate their respective fields.
   2. Select your system architecture.
   3. Click Next.
4.  Create a context in CircleCI and name it **cortex-secrets**.

    > **Note:**
> ImportantThe **cortex-secrets** naming convention for the context is mandatory to ensure functionality and must not be changed.

5.  Store your Cortex Cloud API Key and API ID within the **cortex-secrets** context.

    * If you have an API key:
      1. Copy the **CORTEX_API_KEY** and **CORTEX_API_KEY_ID** variable names from their respective fields in the wizard.
      2. Add the **CORTEX_API_KEY** and **CORTEX_API_KEY_ID** and their corresponding values as separate environment variables (secrets) to the **cortex-secrets** context.
    * If you do not have an API key:
      1. **Click Generate API key** → **Copy the CORTEX_API_KEY and CORTEX_API_KEY_ID and their corresponding values from their respective fields**.
      2. Add the **CORTEX_API_KEY** and **CORTEX_API_KEY_ID** and their corresponding values as separate environment variables to the **cortex-secrets** context.

    > **Note:**
> NoteDo not change the names of the environment variables provided by Cortex Cloud. They are required for proper integration and functionality.

    For more information on context in CircleCI, refer to [Using contexts in CircleCI](https://circleci.com/docs/contexts/).
6. Copy and paste the pre-populated code from the **Configure Job** step of the integration wizard into your `.circleci/config.yaml` file, and click Done.
7. In your `.circleci/config.yaml` file:
   * Verify that the YAML file includes a Docker container image
   * Verify that the context is `cortex-secrets`
   * In the `docker run` command, replace `--repo-id REPO_OWNER/REPO_NAME` values with your repository owner and repository name
8. Check that the **The integration will be created once CircleCI authorizes** message is displayed in the final step of the wizard and click **Done**.

## Verify integration

Verify integration and confirm that the your integrated CircleCI instance has a status of **Connected**.

1. On the **Data Sources & Integrations** page, search for CircleCI in the search bar.
2. Hover over and select the resulting entry.
3. Verify that the status of your CircleCI instance is **Connected**.

## Next steps

View scan results and mitigate issues.

### CircleCI code scan workflow template

Use the [CircleCI code scan workflow template](circleci-for-code-scans/circleci-code-scan-workflow-template.md) to configure Cortex CLI code scanning in your `.circleci/config.yaml` file.

## Manage the integration

#### Instance-level actions

1. Navigate to **Settings** → **Data Sources & Integrations** and search for **CircleCI**.
2. Select the matching result.
3. Locate your instance from the displayed list. Right-click it, then select an option:
   * **Edit instance**: Opens the onboarding wizard, where you can change the instance configuration.
   * **Delete instance**: Deletes the instance and previous scan data.
   * **Copy entire row**: Copies all row values to the clipboard.

#### Repository-level actions

Right-click a connected repository to **Set Scanned Branches**, run a manual scan through **Scan Repository**, modify the **Scan Configuration**, or **Remove Repository**. In **Scan Configuration**, you can toggle scanners and manage pull request behavior.

1. Locate your instance. See [Instance-level actions](#instance-level-actions).
2. Select the instance. A list of connected repositories appears.
3. Right-click a repository, select the required action, then select **Save**.
