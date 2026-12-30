# Automate changes to issue fields using timer scripts

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Customize cases and issues > Customize issue fields and layouts > Manage Cortex XSIAM issue fields > Automate changes to issue fields using timer scripts
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/customize-issue-fields-and-layouts/issue-fields/automate-changes-to-issue-fields-using-timer-scripts
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/customize-issue-fields-and-layouts/issue-fields/create-custom-issue-fields/issue-timer-fields/automate-changes-to-issue-fields-using-timer-scripts
Applies to: Cortex XSIAM, Cortex AgentiX
Products: cortex-xsiam
Summary: Use Cortex XSIAM timer scripts with SLA tags to automate issue field updates, notifications, and actions after timer timeouts.

Scripts in Cortex XSIAM enable you to automate processes. You can create scripts that perform specific actions when a timer field times out. Scripts used with timers must have the SLA tag.

You can use an out-of-the-box or custom script and attach it to an timer issue field.

A common use of scripts for timer fields is to send an email when a timer is breached. You can create a custom script that sends an email to specific users when the script is triggered. You can add this to any timer issue field as needed.
