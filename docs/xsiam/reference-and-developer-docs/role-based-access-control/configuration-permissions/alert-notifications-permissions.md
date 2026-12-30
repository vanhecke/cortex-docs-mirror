# Alert Notifications permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Configuration permissions > Alert Notifications permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/alert-notifications-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/configuration-permissions/alert-notifications-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Manage Cortex XSIAM alert notification rules, templates, and forwarding settings.

Controls access to configure notification rules, templates, and external integration forwarding.:

* Configurations: Manage rules through **Settings** → **Configuration** → **General** → **Notifications**: Includes main notification rules and user notifications.
* External forwarding: Configure through **Settings** → **Configuration** → **Integrations** → **External Applications**.

> **Warning:** ### Caution
>
> **Warning:** Configuring alert notifications requires underlying infrastructure. If forwarding notifications via Syslog, users need access to the Broker Service. For Slack or Email, users need access to the Integrations permissions.

- None: SOC Tier-1 or SOC Tier-2 Analyst: Typically don't need to configure notifications or check notification forwarding destinations.
- None: Threat Hunter: Notification configuration is not typically part of threat hunting.
- View: SOC Tier-3 Analyst: May review notification forwarding.
- View/Edit: Full access to create, modify, and delete notification forwarding. — Security Engineer: Often responsible for configuring notification integrations.

### Required and recommended permissions

Consider adding the following permissions:

- Cases & Issues: View — Notifications can be configured for case-related events; understanding case workflow is essential. Strongly recommended.
- Broker Service: View: Required if using Broker VM for Syslog forwarding of notifications.
- Broker Service: View/Edit: Configure Broker-based Syslog notification channels.
- Integrations: View — Provides visibility into integration health. Consider View/Edit to configure new integration instances used by notification channels. Strongly recommended.
- Query Center: View — Query notification-related data and troubleshoot notification delivery. Recommended.
- Auditing: View — Track changes to notification configurations for compliance. Recommended.
- Dashboards: Enabled — View notification-related dashboards and delivery metrics. Recommended.
