# Configure security settings
> Configure Cortex AgentiX login sessions, approved domains and IP ranges, user expiration, and cookie security policies.
Applies to: AGENTIX
Other versions: XSIAM XDR CLOUD-PM CLOUD-RT DSPM `../../onboard-cortex-xsiam/post-deployment/configure-security-settings.md`
src: cortex-agentix/onboard-cortex-agentix/post-deployment-steps/configure-security-settings

You can configure security settings such as how long users can be logged in Cortex AgentiX, and from which domains and IP ranges users can log in.

| Settings | Options | Description |
|---|---|---|
| Session Expiration | User Login Expiration | The number of hours (between 1 and 24) after which the user's login session expires. You can also choose to automatically log users out after a specified period of inactivity. |
| Session Expiration | Dashboard Expiration | Whether the **Dashboard** page expires at the same time as the user login session or after seven days. This is useful when you view a dashboard on a separate screen.
For example, if you select seven days for dashboards and eight hours for login expiration, and you are currently viewing the **Dashboard** page, the dashboard expiration takes priority (seven days). This ensures that the **Dashboard** page continues to display the widgets for an extended period.
|
| Allowed Sessions | Approved Domains | The domains from which you want to allow user access (login) to Cortex AgentiX. You can add or remove domains as necessary. |
| Allowed Sessions | Approved IP Ranges | The IP ranges from which you want to allow user access (login) to Cortex AgentiX. You can also choose to limit API access from specific IP addresses. |
| User Expiration | Deactivate Inactive User | Deactivate an inactive user, and also set the user deactivation trigger period. By default, user expiration is disabled. When enabled, enter the number of days after which inactive users should be deactivated. |
| SSO User Removal | **Removal period** (30–180 days; Default: 180) | (Administrators only) Permanently remove SSO-provisioned user accounts that have remained inactive for an extended period. This setting applies only to users authenticated via SSO; local and API users are not affected. |
| Same-Site Cookie Policy | Strict / Lax | Configure your Cortex tenant's SameSite cookie security policy by selecting between two settings to control how users log in from external links:

- **Strict** (Recommended): Requires users to reauthenticate when clicking a link from another site, even if they are already signed in.

- **Lax**: Offers a more seamless experience by allowing users to access the tenant directly from external links without needing to log in again. Yet, we advise against this setting for security reasons.

|
| Allowed Domains | Domain Name | The domain names that can be used in your distribution lists for reports. For example, when generating a report, ensure the reports are not sent to email addresses outside your organization. |
