# Alert Notifications permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Configuration permissions > Alert Notifications permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/alert-notifications-permissions
Products: cortex-agentix
Summary: Control access to Cortex AgentiX alert notification settings and forwarding.
Controls access to configure notification rules, templates, and external integration forwarding.

* Configurations: Manage rules through **Settings** → **Configuration** → **General** → **Notifications**: Includes main notification rules and user notifications.
* External forwarding: Configure through **Settings** → **Configuration** → **Integrations** → **External Applications**.

> **Warning:** ### Caution
>
> **Warning:** Configuring alert notifications requires underlying infrastructure. For Slack or Email, users need access to the Integrations permissions.

- None: SOC Tier-1 or SOC Tier-2 Analyst: Typically don't need to configure notifications or check notification forwarding destinations.
- None: Threat Hunter: Notification configuration is not typically part of threat hunting.
- View: SOC Tier-3 Analyst: May review notification forwarding.
- View/Edit: Full access to create, modify, and delete notification forwarding. — Security Engineer: Often responsible for configuring notification integrations.

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Notifications can be configured for case-related events; understanding case workflow is essential. Strongly recommended. |
| Integrations | View | Provides visibility into integration health. Consider View/Edit to configure new integration instances used by notification channels. Strongly recommended. |
| Query Center | View | Query notification-related data and troubleshoot notification delivery. Recommended. |
| Auditing | View | Track changes to notification configurations for compliance. Recommended. |
| Dashboards | Enabled | View notification-related dashboards and delivery metrics. Recommended. |
