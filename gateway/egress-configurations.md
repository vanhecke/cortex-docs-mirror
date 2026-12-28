---
description: >-
  Configure, approve, and manage tenant egress paths for external services in
  Cortex Gateway.
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-xdr-3
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
  - cortex-data-security
  - cortex-xsoar-8-saas
  - cortex-xsoar-8-on-prem
  - cortex-xpanse
---

# Egress configurations

The outgoing communication between tenants and external services is defined either by Cortex or by the user. Using the **Egress Configurations** feature in the Cortex Gateway, the user can define, manage, and approve a tenant's outgoing communication flow, providing greater control over outgoing traffic. For detailed information on which flows are available for you to create a path for your tenant, see [Supported egress flows and paths](#UUID-fa0da114-2f2c-ab76-a5a5-2a75c5e2cac6_bridgehead-idm234770021606889).

{% hint style="warning" %}
Only Account Admin and Instance Admin can submit a request on behalf of a user. Only users with these roles can view the **Egress Configurations** option in the Gateway.

The Account Admin can view all the tenants from the account where requests have been submitted, and the Instance Admin can view all the requests that have been submitted for their tenant.
{% endhint %}

### Egress configuration options in Cortex Gateway

In Cortex Gateway, you can use the **Egress Configurations** for the following options:

* You can create a path.
* You can remove a request that's been approved.
* You can filter by flow.

### Egress configuration parameters

After creating a path for your tenant, it is added to the **Egress configurations** table.

| Parameter       | Description                                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Requester       | <p>The user who is creating the path.</p><p>Only Account Admin and Instance Admin can submit a request on behalf of a user.</p> |
| Requester Email | The email of the requester.                                                                                                     |
| Approver        | The approver is the Account Admin or Instance Admin.                                                                            |
| Approver Email  | The email of the approver.                                                                                                      |
| Route ID        | A unique identifier associated with the path.                                                                                   |
| Status          | <p>The status of the egress path, which can be:</p><ul><li>Approved</li><li>Removed</li></ul>                                   |
| Date of Request | The date the path was created.                                                                                                  |
| Updated         | The date the path was updated.                                                                                                  |

### Supported egress flows and paths

The table includes the list of flows that require egress configuration paths before enabling the outgoing traffic.

| Flow                            | Path                                                                                                                                                                                                                            | Example                                                                       |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| GitHub Server                   | <p>&#x3C;host></p><p>Enter the domain name or IP address of the GitHub instance.</p>                                                                                                                                            | `github.com`                                                                  |
| GitHub (Code Scanning)          | <p>&#x3C;repo_owner></p><p>Enter the owner or organization name of the repository in GitHub.</p>                                                                                                                                | `alicesmith`                                                                  |
| GitLab Self Managed             | <p>&#x3C;host></p><p>Enter the domain name or IP address of the GitLab instance.</p>                                                                                                                                            | `gitlab.com`                                                                  |
| GitLab (Code Scanning)          | <p>&#x3C;project_name></p><p>Enter the project name within GitLab to allow access.</p>                                                                                                                                          | `myproject`                                                                   |
| BitBucket (Code Scanning)       | <p>&#x3C;workspace></p><p>Enter the workspace of your project or repository of the BitBucket application.</p>                                                                                                                   | `engineering-team`                                                            |
| BitBucket Data Center           | <p>&#x3C;host></p><p>Enter the server name of where the BitBucket application is running.</p>                                                                                                                                   | `bitbucket.com`                                                               |
| Azure DevOps (Code Scanning)    | <p>&#x3C;org_name></p><p>Enter the name of the organization of the Azure Repos instance.</p>                                                                                                                                    | `myprojectteam`                                                               |
| TF Run Task Cloud               | <p>&#x3C;org_name><br>Enter the organization name of the TF Run Task Cloud account.</p>                                                                                                                                         | `my-org-name`                                                                 |
| TF Run Task Enterprise          | <ul><li><p>&#x3C;host></p><p>Enter the domain name or IP address of the TF Run Task Enterprise instance.</p></li><li><p>&#x3C;org_name></p><p>Enter the organization name of the TF Run Task Enterprise instance.</p></li></ul> | <ul><li><code>tfruntask.com</code></li><li><code>my-org-name</code></li></ul> |
| External Storage: S3-compatible | <p>&#x3C;host></p><p>Enter the domain name or IP address of the External Storage: S3-compatible</p>                                                                                                                             | `s3browser.com`                                                               |
| External Storage: AWS S3        | <p>&#x3C;bucket_name></p><p>Enter the name of the AWS S3 bucket to allow access.</p>                                                                                                                                            | `my-example-bucket`                                                           |
| Snowflake                       | <p>&#x3C;host></p><p>Enter the host or domain name of the Snowflake account to which you are connecting.</p>                                                                                                                    | `mycompany.snowflakecomputing.com`                                            |
| SonarQube                       | <p>&#x3C;host></p><p>Enter the host address or domain of the SonarQube instance to which you are connecting.</p>                                                                                                                | `sonarqube.mycompany.com`                                                     |
| Webhook                         | <p>&#x3C;host></p><p>Enter the host name of the Webhook endpoint.</p>                                                                                                                                                           | `webhook.mycompany.com`                                                       |
| External storage: AWS SQS       | <p>&#x3C;queue_name></p><p>Enter the name of the AWS SQS queue.</p>                                                                                                                                                             | `my-example-queue`                                                            |
| Splunk                          | <p>&#x3C;host></p><p>Enter the host or domain name of the Splunk instance.</p>                                                                                                                                                  | `splunk.mycompany.com`                                                        |

### Submit a new egress path

1. In the Gateway, on the **Egress Configurations** page, choose the TENANT for which to create a new path.
2. Click **Path**:

* Select the **Requester** from the list of users.
* Select the **Flow** from the list of data service options:
  * In **Path**, enter the egress configuration path.
  * Click **Add** to create a new path.

The path is added to the **Egress configuration** table, showing the details.

### Remove an egress path

Follow the steps to remove a path.

1. In the Gateway, from the **Egress configurations** table, select a path that's been approved.
2. Right-click and select **Remove**.
3.  In the **Remove Path** dialog box, click **Continue**.

    The selected row is greyed out, and the **Status** changes to **Removed**. This is for auditing purposes.
