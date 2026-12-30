# Email security

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Security operations and response > Email security
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/security-operations-and-response/email-security
Products: cortex-xsiam
Summary: Use Cortex XSIAM email security to detect, investigate, and respond to Microsoft 365 threats and third-party alerts.
### Cortex Advanced Email Security

The Advanced Email Security module connects to Microsoft 365 through APIs. It collects message and identity data, detects email threats, and supports investigation and response. It works passively: no mail-flow or MX record changes are required. See [Cortex Advanced Email Security module overview](../../detect-investigate-and-respond-to-threats/cortex-advanced-email-security/cortex-advanced-email-security-module-overview.md) and [Deploy and configure the Email Security module](../../detect-investigate-and-respond-to-threats/cortex-advanced-email-security/deploy-and-configure-the-email-security-module.md).

> **Note:** Use Agentic Response for phishing forensics and blast-radius hunting.

### Third-party email security

Ingest alerts and logs from email security gateways and services, such as Proofpoint, Mimecast, and Microsoft Defender for Office 365, and use Marketplace integrations to respond, for example by searching mailboxes, quarantining messages, or blocking senders. See the vendor-specific data sources in the Cortex XSIAM documentation.
