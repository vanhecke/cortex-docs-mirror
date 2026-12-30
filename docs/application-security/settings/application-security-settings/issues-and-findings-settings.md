# Issues and findings settings

Path: Cortex Cloud Application Security > Settings > Application Security settings > Issues and findings settings
Source: https://cortex-docs.paloaltonetworks.com/application-security/settings/application-security-settings/issues-and-findings-settings
Products: cortex-cloud, appsec
Summary: Set how pre-existing vulnerabilities are classified and how long PR and CI findings stay active.
Select **Issues and Finding Configurations** to determine how Cortex Cloud classifies pre-existing dependency vulnerabilities and how long findings from pull request and CI scans remain active. The page has two sections, Issues and Findings.

### Treat existing SBOM findings as new

In the **Issues** section, the toggle decides whether dependency (SBOM) vulnerabilities that Cortex Cloud already detected count as new findings.

1. Select the **Treat existing SBOM findings as new toggle > Save** at the bottom of the page.

* **ON** (**default**): Previously detected SBOM vulnerabilities are considered new findings. Use when you want every vulnerable dependency visible as current work and covered by policies that target new findings
* **OFF**: Only vulnerabilities detected from the next scan onward are considered new. Use when you onboard a large existing codebase and want policies that target new findings to act only on dependencies introduced from now on

IMPORTANT: Changing the setting does not reclassify findings that already exist.

### PR & CI finding retention

In the **Findings** section, set how long findings from pull request, CI and CLI scans remain active. After the retention period, unresolved findings are automatically marked as inactive. These settings do not apply to branch periodic scans.

In **Retention period**, select a number of Days: 7, 14, 30 (default), 45, 60, or 90, and Save at the bottom of the page.\
Result:

* Takes effect: For future scans only, within 12 hours of the change
* After the period: Unresolved findings are marked as inactive
