# Configure security settings

Path: Cortex Cloud Runtime Security > Onboard and Configure > Post-deployment steps > Set up your environment > Configure security settings
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/configure-security-settings
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/configure-security-settings
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/configure-security-settings
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/configure-security-settings
Applies to: Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Configure Cortex Cloud security settings to protect your tenant and enforce security controls.

You can configure security settings such as how long users can be logged in Cortex Cloud, and from which domains and IP ranges users can log in.

Go to **Settings** → **Configurations** → **General** → **Security Settings**.

- Session Expiration: User Login Expiration — The number of hours (between 1 and 24) after which the user's login session expires. You can also choose to automatically log users out after a specified period of inactivity.
- : Dashboard Expiration — Whether the **Dashboard** page expires at the same time as the user login session or after seven days. This is useful when you view a dashboard on a separate screen.
For example, if you select seven days for dashboards and eight hours for login expiration, and you are currently viewing the **Dashboard** page, the dashboard expiration takes priority (seven days). This ensures that the **Dashboard** page continues to display the widgets for an extended period.
- Allowed Sessions: Approved Domains — The domains from which you want to allow user access (login) to Cortex Cloud. You can add or remove domains as necessary.
- : Approved IP Ranges — The IP ranges from which you want to allow user access (login) to Cortex Cloud. You can also choose to limit API access from specific IP addresses.
- User Expiration: Deactivate Inactive User — Deactivate an inactive user, and also set the user deactivation trigger period. By default, user expiration is disabled. When enabled, enter the number of days after which inactive users should be deactivated.
- SSO User Removal: Removal period (30–180 days; Default: 180) — (Administrators only) Permanently remove SSO-provisioned user accounts that have remained inactive for an extended period. This setting applies only to users authenticated via SSO; local and API users are not affected.
- Same-Site Cookie Policy: Strict
- Same-Site Cookie Policy: Lax
- Allowed Domains: Domain Name — The domain names that can be used in your distribution lists for reports. For example, when generating a report, ensure the reports are not sent to email addresses outside your organization.
