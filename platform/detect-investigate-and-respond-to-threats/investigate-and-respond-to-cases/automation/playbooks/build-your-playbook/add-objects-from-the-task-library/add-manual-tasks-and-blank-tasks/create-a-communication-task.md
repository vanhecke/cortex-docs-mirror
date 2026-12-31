# Create a communication task
> Communication tasks let you send surveys and collect issue data.
Applies to: XDR CLOUD-PM CLOUD-RT AGENTIX
Other versions: XSIAM `../../../../../../../configure-cortex-xsiam/automations/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks/create-a-communication-task.md`
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks/create-a-communication-task, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks/create-a-communication-task, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks/create-a-communication-task, cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks/create-a-communication-task

[only XDR CLOUD-PM CLOUD-RT]

Communication tasks enable you to send surveys to users, both internal and external, to collect data for an issue. The collected data can be used for issue analysis, and also as input for subsequent playbook tasks. For example, you can send a scheduled survey requesting analysts to send specific issue updates or send a single (stand-alone) question survey to determine how an issue was handled.

There are two types of communication tasks:

[/only]

[only AGENTIX]

Create Cortex AgentiX playbook communication tasks to send surveys to internal and external users. Use collected issue data for issue analysis and subsequent playbook tasks. Send scheduled surveys for issue updates. Send a standalone question survey to determine how an issue was handled.

Communication tasks support two survey types:

[/only]

* **Ask tasks**: A conditional task that sends a single-question survey. The answer is used to determine how the playbook proceeds.
* **Data collection tasks**: A data collection task sends a survey of one or more questions. The answers are recorded in context data and can be used as input for subsequent tasks.

[only XDR CLOUD-PM CLOUD-RT]

**About ask tasks**

[/only]

[only AGENTIX]

### Ask Tasks

[/only]

An ask task is a type of conditional task that sends a single question survey, the answer to which determines how a playbook proceeds. If you send the survey to multiple users, the first answer received is used, and subsequent responses are disregarded. For more information about ask task settings, see [Create a conditional task](create-a-conditional-task.md).

Because this is a conditional task, you need to create a condition for each of the answers. For example, if the survey answers include, **`Yes, No, and Maybe`**, there should be a corresponding condition (path) in the playbook for each of these answers.

Users interact with the survey directly from the message, meaning the question appears in the message and they click an answer from the message.

The survey question and the first response is recorded in the issue context data. This enables you to use this response as the input for subsequent playbook tasks.

[only XDR CLOUD-PM CLOUD-RT]

For all ask conditional tasks, a link is generated for each possible answer the recipient can select. If the survey is sent to more than one user, a unique link is created for each possible answer for each individual recipient. These links are visible in the context data of the issue's Work Plan. The links appear under Ask.Links in the context data.

In this example, the message and survey will be sent to recipients every hour for six hours, until a reply is received (it is repeated every 60 minutes, 6 times).

The SLA is six hours. If the SLA is breached, the playbook will proceed according to the Yes condition.

In this example, a message and survey are sent by email to all users with the Analyst role. We are not including a message body because the message subject is the survey question we want recipients to answer. There are three reply options, Yes, No, and Not sure. In the playbook, we will only add conditions for the Yes and No replies. We require recipient authentication, which first involves setting up authentication.

**Create a data collection task**

[/only]

[only AGENTIX]

For all ask conditional tasks, a link is generated for each possible answer the recipient can select. If the survey is sent to more than one user, a unique link is created for each possible answer for each recipient. These links are visible in the context data of the issue's Work Plan. The links appear under Ask.Links in the context data.

### Data Collection tasks

[/only]

The data collection task is a multi-question survey (form) that survey recipients access from a link in the message. Users do not need to log in to access the survey, which is located on a separate site.

All responses are collected and recorded in the issue context data, whether you receive responses from a single user or multiple users. This enables you to use the survey questions and answers as input for subsequent playbook tasks. If responses are received from multiple users, data for multi-select fields and grid fields are aggregated. For all other field types, the response received most recently will override previous responses as it displays in the field. All responses are always available in the context data.

For all data collection tasks, a single link is generated for each recipient of the survey. These links are visible in the context data of the issue's Work Plan. The links appear in the context data under the Links section of that survey.

You can include the following types of questions in the survey.

[only XDR CLOUD-PM CLOUD-RT]

* Stand alone questions. These are presented to users directly in the message, and from which users answer directly in the message (not an external survey).
* Field-based questions. These are based on a specific issue field (either system or custom), for example, an Asset ID field. The response (data) received for these fields automatically populates the field for this issue. For single-select field based questions, the default option is taken from the field’s defined default.

[/only]

[only AGENTIX]

* Stand-alone questions. These are presented to users directly in the message, and users answer directly in the message (not an external survey).
* Field-based questions. These are based on a specific issue field (either system or custom), for example, an Asset ID field. The response (data) received for these fields automatically populates the field for this issue. For single-select field-based questions, the default option is taken from the field’s defined default.

[/only]

How to create a Data Collection task

[only XDR CLOUD-PM CLOUD-RT]

1. From the Task Library pane, click the task you want, for example Blank Task.
2. In the Task Details pane, select the Data Collection Task Type.
3. Enter a meaningful name in the Task Name field for the task that corresponds to the data you are collecting.
4. Select the communication options you want to use to collect the data.

[/only]

[only AGENTIX]

1. From the Task Library pane, click the task you want, for example, Blank Task.
2. In the Task Details pane, select the Data Collection Task Type.
3. Enter a meaningful name in the Task Name field for the task that corresponds to the data you are collecting.
4. Select the communication options you want to use to collect the data.

[/only]

**Message**

[only XDR CLOUD-PM CLOUD-RT]

* Ask by: The method for sending the message and survey. Options are:
  * Task (can always be completed directly in the Workplan)
  * Generated link (appears in the context data): A link to the data collection survey is available in the context data of the task.
  * Email: If you select this option, enter below the subject and message of the email and the email addresses of the users who should receive this message or survey.
* To: The message and survey recipients. You can define by:
  * Selecting from a predefined drop down list.
  * Manually typing email addresses for users and/or external users.
  * Clicking the context icon to define recipients from a context data source.
* CC of the email: A CC email address.
* Subject of the email: The message subject that displays to message recipients. You can write the survey question in the subject field or in the message body field.
* Message body: The message question body to be used in the notification sent to the given users along with the reply options.
* Require users to authenticate: Enable this option to have your SAML or AD authenticate the recipient before allowing them to answer. You must first set up an authentication integration instance and check **Use this instance for external users authentication only** in the integration instance settings.

[/only]

[only AGENTIX]

* Ask by: The method for sending the message and survey. Options are:
  * Task (can always be completed directly in the Workplan)
  * Generated link (appears in the context data): A link to the data collection survey is available in the context data of the task.
  * Email: If you select this option, enter below the subject and message of the email and the email addresses of the users who should receive this message or survey.
* To: The message and survey recipients. You can define by:
  * Selecting from a predefined drop-down list.
  * Manually typing email addresses for users and/or external users.
  * Clicking the context icon to define recipients from a context data source.
* CC of the email: A CC email address.
* Subject of the email: The message subject that displays to message recipients. You can write the survey question in the subject field or in the message body field.
* Message body: The message question body to be used in the notification sent to the given users along with the reply options.
* Require users to authenticate: Enable this option to have your SAML or AD authenticate the recipient before allowing them to answer. You must first set up an authentication integration instance and check **Use this instance for external users authentication only** in the integration instance settings.

[/only]

**Questions**

* **Web Survey Title** sets the title shown on the survey.
* **Short Description** appears above the survey questions. Select **Preview** to review it.
* **Question** sets the question for recipients.
* **Answer Type** supports:
  * Short text
  * Long text
  * Number
  * Single Select
  * Multi select/Array
  * Date picker
  * Attachments
* **Mandatory** requires recipients to answer before submitting.
* **Help Message** appears when recipients hover over the help icon.
* **Placeholder** displays an example value until users enter a value.

Drag questions to change their display order.

**Timing**

* Retry interval (minutes): Determines the wait time between each execution of a command. For example, the frequency (in minutes) that a message and survey are resent to recipients before the response is received.
*   Number of retries: Determines how many times a command attempts to run before generating an error. For example, the maximum number of times a message is sent. If a reply is received, no additional retry messages will be sent.

    Retries are not supported for data collection tasks that have errors sending emails (indicated by a server timeout). This is because retries only work on automation execution failures, not on email delivery issues.
* Task SLA: Set the SLA in granularity of weeks, days, and hours.
* Set task Reminder at: Set a task reminder in granularity of weeks, days, and hours.
* Complete automatically if:
  * Reached task SLA (with or without a reply): This option is grayed out.
  * Received \<enter a number> reply

**Details**

* Tag the result with: Add a tag to the task result. You can use the tag to filter entries in the War Room.
* Task description (Markdown supported): Describe what this task does. You can enter objects from the context data in the description. For example, in a communication task, you can use the recipient’s email address. The value for the object is based on what appears in the context every time the task runs.

**Advanced**

[only XDR CLOUD-PM CLOUD-RT]

* **Register as case timeline record**: If enabled, the results of the task execution appear as a record in the case timeline. If enabled, you must enter a **Record name.** You have the option of adding an **Effective time**, **Description**, **Tags**, and marking the record as evidence and adding an evidence comment.\
  NOTE: Only enter an **Effective time** if you want the same exact time recorded every time the playbook task executes.
* **Using** selects an integration instance. Leave it empty to use all instances.
* **Extend context** appends action results to context data.
* **Ignore outputs** prevents output storage, except extended outputs.
* **Execution timeout (seconds)** sets the command timeout.
* **Indicator Extraction mode** controls extraction:
  * **None** disables indicator extraction.
  * **Inline** extracts indicators before other playbook tasks.
  * **Out of band** extracts indicators while other tasks run.
* **Mark results as note** adds results as a note.
* **Mark results as evidence** adds results as evidence.
* **Run without a worker** runs the task without a worker.
* **Skip this branch if this script/playbook is unavailable** skips unavailable work.
* **Quiet Mode** hides inputs, outputs, and extracted indicators. Errors and warnings remain visible.

[/only]

[only AGENTIX]

* **Register as case timeline record**: If enabled, the results of the task execution appear as a record in the case timeline. If enabled, you must enter a **Record name.** You have the option of adding an **Effective time**, **Description**, **Tags**, and marking the record as evidence and adding an evidence comment.\
  NOTE: Only enter an **Effective time** if you want the same exact time recorded every time the playbook task executes.**Using** selects an integration instance. Leave it empty to use all instances.
* **Extend context** appends action results to context data.
* **Ignore outputs** prevents output storage, except extended outputs.
* **Execution timeout (seconds)** sets the command timeout.
* **Indicator Extraction mode** controls extraction:
  * **None** disables indicator extraction.
  * **Inline** extracts indicators before other playbook tasks.
  * **Out of band** extracts indicators while other tasks run.
* **Mark results as note** adds results as a note.
* **Mark results as evidence** adds results as evidence.
* **Run without a worker** runs the task without a worker.
* **Skip this branch if this script/playbook is unavailable** skips unavailable work.
* **Quiet Mode** hides inputs, outputs, and extracted indicators. Errors and warnings remain visible.

[/only]

5.  Optional: Select **Preview** to customize the email's colors, text, and submit button.

    You can determine the color scheme and how the text in the message header and body appear, as well as the appearance and text of the button the user clicks to submit the survey.

    If you configured a custom logo in server settings, it will appear in the preview.

**Note:**
When customizing HTML for data collection emails, do not apply CSS styles directly to the **`<body>`** tag. Cortex injects your HTML as a fragment into an existing email template and removes the **`<body>`** tag to ensure valid HTML structure. Any styles applied to the **`<body>`** tag will be lost. To ensure your formatting renders correctly, wrap your content in a container element such as a **`<div>`** or **`<span>`** and apply your styles to that container.

```
<body>
    <div style="font-family: sans-serif;">Content</div>
</body>
```

[only XDR CLOUD-PM CLOUD-RT]

5.  Select **Save**.

    The task is added to the playbook editor. A user icon indicates that it requires manual input.
6. Connect tasks in their logical order by dragging a wire between them.
7. Save the playbook.

[/only]

[only AGENTIX]

6. Select **Save**.\
   The task is added to the playbook editor. A user icon indicates that it requires manual input.
7. Connect tasks in their logical order by dragging a wire between them.
8. Save the playbook.

[/only]

**Data collection task examples**

[only XDR CLOUD-PM CLOUD-RT]

**Stand-alone question with a single select answer**

In this example, we create a stand-alone question, with a single-select answer. This question is not mandatory. If we selected the First option is default checkbox, the reply option "0" is the default value in the answer field.

**Field-based using a custom field**

[/only]

[only AGENTIX]

Stand-alone question with a single-select answer

In this example, we create a stand-alone question with a single-select answer. This question is not mandatory. If we select the First option as the default checkbox, the reply option "0" is the default value in the answer field.

[/only]

[only XDR CLOUD-PM AGENTIX]

In this example, we create a question based on a custom issue field that is marked as mandatory. You can add a question based on a field. To add a field, click **Add Question based on field**.

[/only]

[only CLOUD-RT]

In this example, we create a question based on a custom issue field that is marked as mandatory. You can add a question based on a field. To add a field, click **Add Question based on field**

[/only]

**Configure communication task authentication**

When sending a form in a communication task, you can configure user authentication to ensure only authorized users gain access to the form.

[only XDR CLOUD-PM CLOUD-RT]

The authorized users are usually external users not in Cortex, and they will not be able to access anything else in Cortex.

[/only]

[only AGENTIX]

The authorized users are usually external, not in Cortex AgentiX, and they will not be able to access anything else in Cortex AgentiX.

Set up playbook communication task authentication

[/only]

[only XDR CLOUD-RT AGENTIX]

1. Set up your SSO if it is not already configured. See [Authenticate users using SSO](../../../../../../../onboard-cortex-xdr/deployment-steps/set-up-authentication/authenticate-users-using-sso-1.md) for more details.
2. In the Task details of your playbook communication task, check Require users to authenticate to have your SAML or AD authenticate the recipient before allowing them access to the form.\
   .png?alt=media)

[/only]

[only CLOUD-PM]

1. Set up your SSO if it is not already configured. See Authenticate users using SSO for more details.
2. In the Task details of your playbook communication task, check Require users to authenticate to have your SAML or AD authenticate the recipient before allowing them access to the form.\
   .png?alt=media)

[/only]

**Configure NGINX as a reverse proxy to access data collection links in emails**

[only XDR CLOUD-PM CLOUD-RT]

If you are using NGINX as a reverse proxy with SSL termination, configure the NGINX configuration file to enable accessing data collection links in emails.

[/only]

[only AGENTIX]

If you are using NGINX as a reverse proxy with SSL termination, configure the NGINX configuration file to enable access to data collection links in emails.

[/only]

1. Navigate to `/etc/nginx/sites-available/` and open the NGINX configuration file.
2.  Update the file with the following configurations:

    ```
    server {
    	listen 443 ssl;
    	server_name <PROXY DOMAIN>;


    	ssl_certificate <path to CRT file>;
    	ssl_certificate_key <path to KEY file>;
    	ssl_protocols TLSv1.2 TLSv1.3;
    	ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384';
    	ssl_prefer_server_ciphers on;


    	location / {
    		proxy_pass https://<XSOAR DOMAIN>;
    		proxy_cookie_domain <XSOAR DOMAIN> <PROXY DOMAIN>;
    		proxy_pass_header Set-Cookie;
    		proxy_set_header X-Real-IP $remote_addr;
    		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    		proxy_set_header X-Forwarded-Proto $scheme;
    		}

    	} 
    ```
