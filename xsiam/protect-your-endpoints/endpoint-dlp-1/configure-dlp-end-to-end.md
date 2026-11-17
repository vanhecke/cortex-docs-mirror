---
description: >-
  Set up Cortex Data Loss Prevention in Cortex, including endpoint settings,
  browser extensions, applications, and data-in-motion rules.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# Configure DLP end-to-end

This section describes how to get up and running with Cortex DLP, including how to define Endpoint DLP settings, add applications and application groups, and define data-in-motion rules.

### Onboarding checklist for DLP

We recommend following these steps to ensure all requirements for setting up DLP are met, protecting sensitive data, and maintaining compliance with your organization's standards.

{% stepper %}
{% step %}
### Step 1. Configure endpoint DLP settings

Configure endpoint DLP settings to define your organization's DLP setup.

See [Configure endpoint DLP settings](configure-dlp-end-to-end/configure-endpoint-dlp-settings).
{% endstep %}

{% step %}
### Step 2. Install the DLP browser extension

Install the DLP browser extension on your endpoint. This extension works with the DLP agent to monitor and enforce security policies on web-based activities.

See [Install DLP browser extension on your endpoint.](configure-dlp-end-to-end/install-the-dlp-browser-extension-on-your-endpoint)
{% endstep %}

{% step %}
### Step 3. Check permissions for user roles

Verify that **Data Security Admin** can create, manage, and remove data-in-motion rules.

See [Check for permissions for user roles](../../onboard-cortex-xsiam/deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups).
{% endstep %}

{% step %}
### Step 4. Add applications

Add local and web applications to the application group when selecting source and destination in the data-in-motion rule.

See [Create endpoint applications](configure-dlp-end-to-end/create-endpoint-applications).
{% endstep %}

{% step %}
### Step 5. Add application groups

Create application groups for the source and destination in the data-in-motion rule.

See [Create endpoint application groups](configure-dlp-end-to-end/create-endpoint-application-groups).
{% endstep %}

{% step %}
### Step 6. Define DLP rules

Rules control sensitive data transfers based on context. They can block, allow, or report transfers.

See [Create data-in-motion rules](configure-dlp-end-to-end/create-data-in-motion-rules).
{% endstep %}

{% step %}
### Step 7. DLP status in all endpoints

View the extension and DLP installation status on each endpoint.

See [DLP status in all endpoints](configure-dlp-end-to-end/dlp-status-in-all-endpoints).
{% endstep %}

{% step %}
### Step 8. Investigate DLP issues

Open the DLP issue card to review the evidence for a data-in-motion rule violation, retrieve the file that triggered the issue, and manage the issue.

See [View the DLP issue card panel](configure-dlp-end-to-end/view-the-dlp-issue-card-panel).
{% endstep %}

{% step %}
### Step 9. Monitor DLP with the Endpoint DLP dashboard

Track DLP coverage, top sensitive data, top destinations, and blocked data across your organization.

See [Endpoint DLP dashboard](configure-dlp-end-to-end/endpoint-dlp-dashboard).
{% endstep %}
{% endstepper %}
