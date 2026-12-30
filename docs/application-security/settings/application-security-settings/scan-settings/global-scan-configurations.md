# Global scan configurations

Path: Cortex Cloud Application Security > Settings > Application Security settings > Scan settings > Global scan configurations
Source: https://cortex-docs.paloaltonetworks.com/application-security/settings/application-security-settings/scan-settings/global-scan-configurations
Products: cortex-cloud, appsec
Summary: Set the scan baseline for every repository in the tenant.
Set the tenant scan baseline through G**lobal Scan Configuration**. The top of the page shows two counts, **Repos with Global Configuration** and **Repos with Custom Configuration**. Repositories that existed before the baseline was introduced are counted as **Custom**.

**Permission**: Opening the page requires the Asset Inventory permission. Changing the baseline requires a separate edit permission; see [#roles-and-access](../../about-settings.md).

1. In **Scanners**, set each scanner:
2. **Infrastructure as code (IaC):** Scans Terraform, CloudFormation, Kubernetes, and Helm chart misconfigurations.
3. **Software composition analysis (SCA)**: Identifies vulnerabilities in open-source dependencies.
   1. Select **Package reachability** to determine whether affected packages are used by the application.
   2. Select **Function reachability** to check whether vulnerable functions are called. Function reachability requires Package reachability. Turning SCA off clears and disables both.\
      See sca-reachability for more information.
4. **Secrets detection**: Detects exposed API keys, tokens, and credentials.
   1. Select **Git history scan** to scan the entire Git history
   2. Select **Secret validation** to validate detected secrets against their respective services.\
      **Note**: Turning Secrets detection off clears and disables both options.
5. **In Pull request scanning**
   1. Select **Scan pull requests** to scan new and updated pull requests
   2. Select **Fail PR on scan error** to block pull request merging when the scan encounters an error
6. **In Tagging bot**, select **Tag blocks** to add security context tags to identified code blocks.
7. **In Exclude paths**, enter a comma-separated list of paths and glob patterns, for example `/tests/, /examples/, *.mock.ts`.
8. **In Scope exclusions**, turn on **Include archived repositories** to scan archived repositories. The setting is off by default and exists only on this page. It applies to the whole tenant, including repositories set to Custom, whichever save option you choose.
9. Select **Save**.
   * **With no Custom repositories**, the Apply global changes confirmation opens. Go to step 11.
   * **With Custom repositories**, the Apply global changes dialog opens. Continue with step 8.
10. **The Apply global changes** dialog reads **Choose how to apply these configuration updates across your repositories**. Select one option, then select **Save**:
    * **Preserve custom configurations**: Updates only the repositories currently using global settings. Custom setups won't change. This is the routine choice.
    * **Overwrite all custom configurations**: Updates all repositories. Before you choose it, read the caution below this procedure.
11. Select **Save** (when there are no custom repositories) otherwise select **Apply**.

**Caution**: Overwrite all custom configurations permanently replaces every per-repository override. The overridden settings are a one-time action that cannot be recovered.

## Reset the baseline to the system default

1. Select **Reset to default**. The button is available only when the page has unsaved changes or differs from the default.
2. The Reset to default? dialog cautions that resetting will restore the default configuration and discard any unsaved changes. Select one option below, then select Reset to default:
   * **Preserve custom configurations**: Reset only repositories currently using the default/global configuration. Custom configurations won't change\
     **Note**: To return a single repository to the baseline, switch it to Global in its own Scan Configuration dialog. See [#return-a-repository-to-the-global-baseline](custom-scan-configurations.md).
   * **Overwrite all custom configurations**: Reset all repositories to the default configuration, including repositories with custom settings
3. Confirm the reset. The reset saves at once, discards unsaved changes and cannot be undone.

IMPORTANT: Verify configuration settings after every reset.
