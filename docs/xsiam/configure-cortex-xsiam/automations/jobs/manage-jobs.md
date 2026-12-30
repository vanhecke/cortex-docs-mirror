# Manage jobs

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Automations > Jobs > Manage jobs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/jobs/manage-jobs
Products: cortex-xsiam
Summary: Create, manage, and schedule Cortex XSIAM playbook jobs.
A job is an automated playbook task or set of playbook tasks that are scheduled to run at predefined intervals or under specific conditions. Jobs can be used for data enrichment, periodic reporting, threat intelligence gathering, or any repetitive operational tasks that need to be performed regularly without manual intervention. There are two types of jobs:

* Time-triggered jobs run at specific times: For example, you can schedule a time-triggered job to run nightly and remove expired indicators.
* Jobs triggered by a delta or change in a feed: For example, you can define an event-triggered job to run a playbook when a specified TIM feed finishes a fetch operation for new indicators.

> **Note:** - Only user roles with View/Edit permission can create jobs and view/edit job runs. For more information, see [Jobs permissions](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/jobs-permissions.md).
> - If the job owner has been removed from Cortex XSIAM, the job will fail to run. In this case, you must change the owner to a current user.

On the **Jobs** page, you can:

- Create a new job: Click **New Job**.
- Edit an existing job: In the table, select a job and click **Edit**.
- Perform additional job management: Run now
- Perform additional job management: Disable
- Perform additional job management: Enable
- Perform additional job management: Pause
- Perform additional job management: Resume
- Perform additional job management: Abort
- Perform additional job management: Delete
- View job status: Running
- View job status: Waiting
- View job status: Error
- View job status: Disabled
- View job status: Time Triggered
- View job status: Event Triggered
- Search for a specific job: Enter a search query in the filter field. You can also save a filter.
- View job details in the table: Name
- View job details in the table: Job Status
- View job details in the table: Last Run
- View job details in the table: Next Run
- View job details in the table: Description
- View job details in the table: Playbook
- View job details in the table: **Owner**
- View job details in the table: **ID**
- View job details in the table: **Trigger**
- View job details in the table: **Job Schedule**: This column shows a human-readable description of a cron schedule for a job.
- View job details in the table: **Attachments**
