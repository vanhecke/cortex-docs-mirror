# Disable issue exception rules
> Disable Cortex issue exception rules to stop creating exceptions for matching issues. Disabled rules cannot be re-enabled.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/create-issue-exceptions/disable-issue-exception-rules, cortex-xdr/configure-cortex-xdr/customize-cases-and-issues/create-issue-exceptions/disable-issue-exception-rules, cortex-cloud-posture-management/cases-and-issues/customize-cases-and-issues/create-issue-exceptions/disable-issue-exception-rules, cortex-cloud-runtime-security/cases-and-issues/customize-cases-and-issues/create-issue-exceptions/disable-issue-exception-rules, cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/create-issue-exceptions/disable-issue-exception-rules

Disabling an issue exception rule turns the exception rule off so that it no longer creates issue exceptions.

[only XSIAM]

**Warning:**
You cannot delete issue exception rules. You can disable them so that they no longer create issues.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**Note:**
You cannot delete issue exception rules. You can disable them so that they no longer create issues.

[/only]

You cannot re-enable an issue exception rule after it has been disabled.

1. The navigation path depends on your RBAC permissions and tenant configuration. Take one of the following paths:
   * **Settings** → **Issue Exception & Exclusion**
   * **Settings** → **Exception Management** → **Issue Exception & Exclusion**
   * **Settings** → **Exception Configurations**
2. Right-click a rule and select Disable.
