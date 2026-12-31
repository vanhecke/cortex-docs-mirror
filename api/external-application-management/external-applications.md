# External Applications
Applies to: XSIAM XDR CLOUD
src: xsiam-api/external-application-management/external-applications, xdr-api/external-application-management/external-applications, cortex-cloud-api/cortex-cloud-external-application-management/external-applications

Manage external application integrations for Cortex.

## List all applications

> Retrieves a list of external applications (AWS SQS, AWS S3, AWS Security Hub, Syslog, Splunk, and webhook) and their attributes. The meaning behind all attributes in this response could be found in the \`\`\`ExternalApplication\`\`\` schema. Please note that the field \`\`\`connection\_config\`\`\` is retrieved with masked attributes for security purposes; examples are provided in the sample response shown for this endpoint. For AWS Security Hub applications, \`\`\`role\_arn\`\`\` and \`\`\`aws\_account\_id\`\`\` are masked. This endpoint has no application type filter; to retrieve only one type, filter the results on \`\`\`application\_type\`\`\`. Please note that the \`\`\`last\_modified\_by\`\`\`, \`\`\`last\_error\`\`\`, and \`\`\`last\_error\_at\`\`\` attributes are not populated for Syslog integrations.

[shared B0001 B0002]

Tag `External Applications`

**GET** `/platform/integration/v1/external-application` (listApplications)
Responses:
- 200: A list of applications.
  - `data` (array of `ExternalApplication`)
- 401: Unauthorized access
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 403: Unauthorized access due to lack of sufficient permissions
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 404: The External Applications APIs are not enabled for this tenant.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 500: Internal server error. A unified status for API communication type errors. The ```err_extra``` field contains an operation-specific summary.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (["string","null"]): Additional error details, if available

Schemas:
- `ExternalApplication` (object): Enumerates the various attributes of an external application object
  - Enumerates the various attributes of an external application object
  - `application_id` (["string","integer"]): Unique identifier of the application. A UUID string for webhook, Splunk, AWS SQS, AWS S3, and AWS Security Hub applications; an integer for Syslog applications.
  - `application_type` (string, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub): The type of application instance.
  - `connection_config` (`ConnectionConfig`)
  - `created_at` (integer int64): Timestamp when the application was created.
  - `description` (string): Description of the application.
  - `last_error` (["string","null"]): Description summarizing that last known error for the given external application. ```null``` if the application has not reported an error.
  - `last_error_at` (["integer","null"] int64): Timestamp of the last error. ```null``` if the application has not reported an error.
  - `last_modified_by` (string): Identifier of the user or API key that last modified the application.
  - `modified_at` (integer int64): Timestamp of the last modification.
  - `name` (string): Name of the application.
  - `status` (string, default `connected`, enum: connected, warning, disabled, error, in_progress, pending_authorization, authorization_failure, incomplete, pending): Current status of the application.
- `AwsS3ConnectionConfig` (object) S3ConnectionConfig.: Enumerates the configuration parameters for aws s3 external applications
  - Enumerates the configuration parameters for aws s3 external applications
  - `region` (string, required): AWS region where the S3 bucket resides
  - `role_arn` (string, required): Role ARN associated with the IAM role for S3 access
  - `roll_up_interval` (integer int32, default `60`, enum: 15, 30, 60, 180): Roll-up interval for metrics or data aggregation (in minutes)
  - `s3_uri` (string, required, pattern `^s3://.+/$`): Amazon S3 bucket URI. Must start with ```s3://``` and end with ```/```.
- `AwsSqsConnectionConfig` (object) SQSConnectionConfig.: Enumerates the configuration parameters for aws sqs external applications
  - Enumerates the configuration parameters for aws sqs external applications
  - `access_key` (string): AWS access key ID. Required when ```connection_type``` is ```ACCESS_KEY```.
  - `connection_type` (string, default `ROLE_ARN`, enum: ROLE_ARN, ACCESS_KEY): Authentication method for the SQS queue. When ```ROLE_ARN``` (the default), ```role_arn``` is required and ```access_key``` and ```secret_key``` must be omitted. When ```ACCESS_KEY```, ```access_key``` and ```secret_key``` are required and ```role_arn``` must be omitted.
  - `queue_url` (string uri, required): The SQS queue destination URL.
  - `role_arn` (string): IAM role ARN. Required when ```connection_type``` is ```ROLE_ARN```.
  - `secret_key` (string): AWS secret access key. Required when ```connection_type``` is ```ACCESS_KEY```.
- `ConnectionConfig` (object): Connection configuration based on application_type.
  - oneOf:
    - `WebhookConnectionConfig`
    - `SplunkConnectionConfig`
    - `AwsSqsConnectionConfig`
    - `AwsS3ConnectionConfig`
    - `SecurityHubConnectionConfig`
    - `SyslogConnectionConfig`
  - (object): Connection configuration based on application_type.
- `SecurityHubConnectionConfig` (object): Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - `aws_account_id` (string, required, pattern `^[0-9]{12}$`): Your 12-digit AWS account ID. Cortex uses it to build the Security Hub product ARN (```arn:aws:securityhub:<region>:<account-id>:product/<account-id>/default```) and to populate the ```AwsAccountId``` field of each finding. Leading and trailing whitespace is trimmed.
  - `default_region` (string, required): The AWS region code where Security Hub is enabled, for example ```us-east-1``` or ```eu-west-1```. Findings are sent to this region when they cannot be routed to the affected asset's own region, and it is also the fallback region when a send to a regional endpoint fails. Must be a lowercase region code; uppercase values are rejected as an invalid region. Leading and trailing whitespace is trimmed.
  - `role_arn` (string, required, pattern `^arn:(aws|aws-cn|aws-us-gov):iam::\d{12}:role/[\w+=,.@-]+$`): ARN of an IAM role in your AWS account that has the ```securityhub:BatchImportFindings``` permission. Cortex assumes this role through web identity federation, so the role's trust policy must trust the Cortex service account identity. Leading and trailing whitespace is trimmed.
  - `security_hub_format` (string, default `ASFF`, enum: ASFF): The finding format. AWS Security Finding Format (```ASFF```) is the only supported value. The value is case-insensitive and is stored and returned as ```ASFF```; any other value is rejected. If omitted, defaults to ```ASFF```.
  - `send_by_asset_region` (boolean, default `false`): When ```true```, each finding is sent to the Security Hub region that matches the affected asset's AWS region; findings without an asset region are sent to ```default_region```. When ```false``` (the default), all findings are sent to ```default_region```.
- `SplunkConnectionConfig` (object): Enumerates the configuration parameters for splunk external applications
  - Enumerates the configuration parameters for splunk external applications
  - `auth_token` (string, required): HEC authentication token.
  - `hec_endpoint` (string uri, required): Splunk HTTP Event Collector (HEC) endpoint.
- `SyslogConnectionConfig` (object): Enumerates the configuration parameters for syslog external applications
  - Enumerates the configuration parameters for syslog external applications
  - `address` (string, required): IP address or fully qualified domain name (FQDN) of the syslog server.
  - `facility` (string, enum: FAC_KERNEL, FAC_USER, FAC_MAIL, FAC_SYSTEM, FAC_SECURITY, FAC_SYSLOG, FAC_PRINTER, FAC_NETWORK, FAC_UUCP, FAC_CLOCK, FAC_AUTH, FAC_FTP, FAC_NTP, FAC_LOG_AUDIT, FAC_LOG_ALERT, FAC_CLOCK2, FAC_LOCAL0, FAC_LOCAL1, FAC_LOCAL2, FAC_LOCAL3, FAC_LOCAL4, FAC_LOCAL5, FAC_LOCAL6, FAC_LOCAL7): One of the syslog standard facility values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
  - `port` (integer, required)
  - `protocol` (string, required, enum: UDP, TCP, TLS)
  - `security_info` (["object","null"]): TLS settings for the syslog connection. Required when ```protocol``` is ```TLS```, and not allowed for other protocols. Returned as ```null``` when TLS is not used.
    - `certificate_content` (string binary): Binary string of the certificate.
    - `certificate_name` (string): When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
    - `ignore_cert_errors` (boolean, default `false`): Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to true, logs will be forwarded even if the certificate contains errors.
- `WebhookConnectionConfig` (object): Enumerates the configuration parameters for webhook external applications
  - Enumerates the configuration parameters for webhook external applications
  - `headers` (object): Custom HTTP headers to include.
  - `http_method` (string, default `POST`, enum: POST, PUT)
  - `url` (string uri, required, pattern `^https://`): Webhook URL. Must start with ```https://```.

## Create a new application

> Allows the user to create a new external application integration and specify its attributes. To see the possible \`\`\`application\_type\`\`\` values, please check the relevant enum in the \`\`\`ExternalApplication\`\`\` schema for additional information. The \`\`\`connection\_config\`\`\` attribute is where a user would define AWS SQS, AWS S3, AWS Security Hub, Splunk, Syslog, and webhook configurations; the required formats for these fields are documented in the respective schemas that are linked to the base \`\`\`ConnectionConfig\`\`\` schema. Please ensure that you have setup the proper egress configurations on the Cortex Gateway; this API verifies the new connection against the egress configurations specified for the given tenant. AWS Security Hub applications don't require an egress configuration, because Security Hub endpoints are AWS-owned and already allowed. If assistance is required, please utilize the cue on the UI menu for creating a new external application configuration.

[shared B0001 B0002]

Tag `External Applications`

**POST** `/platform/integration/v1/external-application` (createApplication)
Request body (application/json): The external application to create. The ```name```, ```application_type```, and ```connection_config``` fields are required. The ```application_id```, ```status```, ```created_at```, ```modified_at```, and ```last_modified_by``` fields are set by the server and must not be sent.:
- `ExternalApplicationRequest`
Responses:
- 201: Application successfully created.
  - `ExternalApplicationResponse`
- 400: Bad request for external application create call. Errors here could come from validations of input, egress failures, test connection issues, and more. For AWS Security Hub applications, ```connection_config``` validation errors include: ```Missing required field '<field>' in connection_config for Security Hub application```, ```Invalid AWS region '<value>' in Security Hub connection_config```, ```Invalid role ARN format for Security Hub ROLE_ARN authentication in connection_config```, ```Invalid aws_account_id '<value>': must be a 12-digit AWS account ID```, and ```security_hub_format only accepts 'ASFF' in Security Hub connection_config```.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 401: Unauthorized access
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 403: Unauthorized access due to lack of sufficient permissions
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 404: The External Applications APIs are not enabled for this tenant.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 500: Internal server error. A unified status for API communication type errors. The ```err_extra``` field contains an operation-specific summary.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (["string","null"]): Additional error details, if available

Schemas:
- `ExternalApplicationRequest` (object): Enumerates the parameters for an external application request object
  - Enumerates the parameters for an external application request object
  - `request_data` (object, required)
    - `application_type` (string, required, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub): The type of application instance.
    - `connection_config` (`ConnectionConfig`, required)
    - `description` (string, maxLength 512): Description of the application.
    - `name` (string, required, minLength 1, maxLength 256): Name of the application.
- `ExternalApplicationResponse` (object): Enumerates the various attributes of an external application response object
  - Enumerates the various attributes of an external application response object
  - `data` (object)
    - `application_id` (["string","integer"]): Unique identifier of the application. A UUID string for webhook, Splunk, AWS SQS, AWS S3, and AWS Security Hub applications; an integer for Syslog applications.
    - `application_type` (string, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub): The type of application instance.
    - `connection_config` (`ConnectionConfig`)
    - `created_at` (integer int64): Timestamp when the application was created.
    - `description` (string): Description of the application.
    - `last_error` (["string","null"]): Description summarizing that last known error for the given external application. ```null``` if the application has not reported an error.
    - `last_error_at` (["integer","null"] int64): Timestamp of the last error. ```null``` if the application has not reported an error.
    - `last_modified_by` (string): Identifier of the user or API key that last modified the application.
    - `modified_at` (integer int64): Timestamp of the last modification.
    - `name` (string, maxLength 256): Name of the application.
    - `status` (string, default `connected`, enum: connected, warning, disabled, error, in_progress, pending_authorization, authorization_failure, incomplete, pending): Current status of the application.
- `AwsS3ConnectionConfig` (object) S3ConnectionConfig.: Enumerates the configuration parameters for aws s3 external applications
  - Enumerates the configuration parameters for aws s3 external applications
  - `region` (string, required): AWS region where the S3 bucket resides
  - `role_arn` (string, required): Role ARN associated with the IAM role for S3 access
  - `roll_up_interval` (integer int32, default `60`, enum: 15, 30, 60, 180): Roll-up interval for metrics or data aggregation (in minutes)
  - `s3_uri` (string, required, pattern `^s3://.+/$`): Amazon S3 bucket URI. Must start with ```s3://``` and end with ```/```.
- `AwsSqsConnectionConfig` (object) SQSConnectionConfig.: Enumerates the configuration parameters for aws sqs external applications
  - Enumerates the configuration parameters for aws sqs external applications
  - `access_key` (string): AWS access key ID. Required when ```connection_type``` is ```ACCESS_KEY```.
  - `connection_type` (string, default `ROLE_ARN`, enum: ROLE_ARN, ACCESS_KEY): Authentication method for the SQS queue. When ```ROLE_ARN``` (the default), ```role_arn``` is required and ```access_key``` and ```secret_key``` must be omitted. When ```ACCESS_KEY```, ```access_key``` and ```secret_key``` are required and ```role_arn``` must be omitted.
  - `queue_url` (string uri, required): The SQS queue destination URL.
  - `role_arn` (string): IAM role ARN. Required when ```connection_type``` is ```ROLE_ARN```.
  - `secret_key` (string): AWS secret access key. Required when ```connection_type``` is ```ACCESS_KEY```.
- `ConnectionConfig` (object): Connection configuration based on application_type.
  - oneOf:
    - `WebhookConnectionConfig`
    - `SplunkConnectionConfig`
    - `AwsSqsConnectionConfig`
    - `AwsS3ConnectionConfig`
    - `SecurityHubConnectionConfig`
    - `SyslogConnectionConfig`
  - (object): Connection configuration based on application_type.
- `SecurityHubConnectionConfig` (object): Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - `aws_account_id` (string, required, pattern `^[0-9]{12}$`): Your 12-digit AWS account ID. Cortex uses it to build the Security Hub product ARN (```arn:aws:securityhub:<region>:<account-id>:product/<account-id>/default```) and to populate the ```AwsAccountId``` field of each finding. Leading and trailing whitespace is trimmed.
  - `default_region` (string, required): The AWS region code where Security Hub is enabled, for example ```us-east-1``` or ```eu-west-1```. Findings are sent to this region when they cannot be routed to the affected asset's own region, and it is also the fallback region when a send to a regional endpoint fails. Must be a lowercase region code; uppercase values are rejected as an invalid region. Leading and trailing whitespace is trimmed.
  - `role_arn` (string, required, pattern `^arn:(aws|aws-cn|aws-us-gov):iam::\d{12}:role/[\w+=,.@-]+$`): ARN of an IAM role in your AWS account that has the ```securityhub:BatchImportFindings``` permission. Cortex assumes this role through web identity federation, so the role's trust policy must trust the Cortex service account identity. Leading and trailing whitespace is trimmed.
  - `security_hub_format` (string, default `ASFF`, enum: ASFF): The finding format. AWS Security Finding Format (```ASFF```) is the only supported value. The value is case-insensitive and is stored and returned as ```ASFF```; any other value is rejected. If omitted, defaults to ```ASFF```.
  - `send_by_asset_region` (boolean, default `false`): When ```true```, each finding is sent to the Security Hub region that matches the affected asset's AWS region; findings without an asset region are sent to ```default_region```. When ```false``` (the default), all findings are sent to ```default_region```.
- `SplunkConnectionConfig` (object): Enumerates the configuration parameters for splunk external applications
  - Enumerates the configuration parameters for splunk external applications
  - `auth_token` (string, required): HEC authentication token.
  - `hec_endpoint` (string uri, required): Splunk HTTP Event Collector (HEC) endpoint.
- `SyslogConnectionConfig` (object): Enumerates the configuration parameters for syslog external applications
  - Enumerates the configuration parameters for syslog external applications
  - `address` (string, required): IP address or fully qualified domain name (FQDN) of the syslog server.
  - `facility` (string, enum: FAC_KERNEL, FAC_USER, FAC_MAIL, FAC_SYSTEM, FAC_SECURITY, FAC_SYSLOG, FAC_PRINTER, FAC_NETWORK, FAC_UUCP, FAC_CLOCK, FAC_AUTH, FAC_FTP, FAC_NTP, FAC_LOG_AUDIT, FAC_LOG_ALERT, FAC_CLOCK2, FAC_LOCAL0, FAC_LOCAL1, FAC_LOCAL2, FAC_LOCAL3, FAC_LOCAL4, FAC_LOCAL5, FAC_LOCAL6, FAC_LOCAL7): One of the syslog standard facility values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
  - `port` (integer, required)
  - `protocol` (string, required, enum: UDP, TCP, TLS)
  - `security_info` (["object","null"]): TLS settings for the syslog connection. Required when ```protocol``` is ```TLS```, and not allowed for other protocols. Returned as ```null``` when TLS is not used.
    - `certificate_content` (string binary): Binary string of the certificate.
    - `certificate_name` (string): When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
    - `ignore_cert_errors` (boolean, default `false`): Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to true, logs will be forwarded even if the certificate contains errors.
- `WebhookConnectionConfig` (object): Enumerates the configuration parameters for webhook external applications
  - Enumerates the configuration parameters for webhook external applications
  - `headers` (object): Custom HTTP headers to include.
  - `http_method` (string, default `POST`, enum: POST, PUT)
  - `url` (string uri, required, pattern `^https://`): Webhook URL. Must start with ```https://```.

## Update an existing application (full replacement)

> Allows the user to edit an external application and specify its new attributes. To see the possible \`\`\`application\_type\`\`\` values, please check the relevant enum in the \`\`\`ExternalApplication\`\`\` schema for additional information. The \`\`\`connection\_config\`\`\` attribute is where a user would define AWS SQS, AWS S3, AWS Security Hub, Splunk, Syslog, and webhook configurations; the required formats for these fields are documented in the respective schemas that are linked to the base \`\`\`ConnectionConfig\`\`\` schema. Please ensure that you have setup the proper egress configurations on the Cortex Gateway; this API verifies the new connection against the egress configurations specified for the given tenant. AWS Security Hub applications don't require an egress configuration, because Security Hub endpoints are AWS-owned and already allowed. If assistance is required, please utilize the cue on the UI menu for creating a new external application configuration.

[shared B0001 B0002]

Tag `External Applications`

**PUT** `/platform/integration/v1/external-application/{application_id}` (updateApplication)
Path parameters: `application_id` (string, required): The unique identifier of the application: a UUID for webhook, Splunk, AWS SQS, AWS S3, and AWS Security Hub applications, or the integer ID for Syslog applications.
Request body (application/json): Application object to update. Must include all non-readOnly required fields: ```name```,```application_type```,```connection_config```. Please note that one cannot update the ```application_type``` of an existing external application; this field must stay constant.:
- `ExternalApplicationRequest`
Responses:
- 200: Application updated successfully.
  - `ExternalApplicationResponse`
- 400: Bad request for external application update call. Errors here could come from validations of input, egress failures, test connection issues, and more. For AWS Security Hub applications, ```connection_config``` validation errors include: ```Missing required field '<field>' in connection_config for Security Hub application```, ```Invalid AWS region '<value>' in Security Hub connection_config```, ```Invalid role ARN format for Security Hub ROLE_ARN authentication in connection_config```, ```Invalid aws_account_id '<value>': must be a 12-digit AWS account ID```, and ```security_hub_format only accepts 'ASFF' in Security Hub connection_config```.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 401: Unauthorized access
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 403: Unauthorized access due to lack of sufficient permissions
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 404: The External Applications APIs are not enabled for this tenant.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 500: Internal server error. A unified status for API communication type errors. The ```err_extra``` field contains an operation-specific summary.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (["string","null"]): Additional error details, if available

Schemas:
- `ExternalApplicationRequest` (object): Enumerates the parameters for an external application request object
  - Enumerates the parameters for an external application request object
  - `request_data` (object, required)
    - `application_type` (string, required, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub): The type of application instance.
    - `connection_config` (`ConnectionConfig`, required)
    - `description` (string, maxLength 512): Description of the application.
    - `name` (string, required, minLength 1, maxLength 256): Name of the application.
- `ExternalApplicationResponse` (object): Enumerates the various attributes of an external application response object
  - Enumerates the various attributes of an external application response object
  - `data` (object)
    - `application_id` (["string","integer"]): Unique identifier of the application. A UUID string for webhook, Splunk, AWS SQS, AWS S3, and AWS Security Hub applications; an integer for Syslog applications.
    - `application_type` (string, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub): The type of application instance.
    - `connection_config` (`ConnectionConfig`)
    - `created_at` (integer int64): Timestamp when the application was created.
    - `description` (string): Description of the application.
    - `last_error` (["string","null"]): Description summarizing that last known error for the given external application. ```null``` if the application has not reported an error.
    - `last_error_at` (["integer","null"] int64): Timestamp of the last error. ```null``` if the application has not reported an error.
    - `last_modified_by` (string): Identifier of the user or API key that last modified the application.
    - `modified_at` (integer int64): Timestamp of the last modification.
    - `name` (string, maxLength 256): Name of the application.
    - `status` (string, default `connected`, enum: connected, warning, disabled, error, in_progress, pending_authorization, authorization_failure, incomplete, pending): Current status of the application.
- `AwsS3ConnectionConfig` (object) S3ConnectionConfig.: Enumerates the configuration parameters for aws s3 external applications
  - Enumerates the configuration parameters for aws s3 external applications
  - `region` (string, required): AWS region where the S3 bucket resides
  - `role_arn` (string, required): Role ARN associated with the IAM role for S3 access
  - `roll_up_interval` (integer int32, default `60`, enum: 15, 30, 60, 180): Roll-up interval for metrics or data aggregation (in minutes)
  - `s3_uri` (string, required, pattern `^s3://.+/$`): Amazon S3 bucket URI. Must start with ```s3://``` and end with ```/```.
- `AwsSqsConnectionConfig` (object) SQSConnectionConfig.: Enumerates the configuration parameters for aws sqs external applications
  - Enumerates the configuration parameters for aws sqs external applications
  - `access_key` (string): AWS access key ID. Required when ```connection_type``` is ```ACCESS_KEY```.
  - `connection_type` (string, default `ROLE_ARN`, enum: ROLE_ARN, ACCESS_KEY): Authentication method for the SQS queue. When ```ROLE_ARN``` (the default), ```role_arn``` is required and ```access_key``` and ```secret_key``` must be omitted. When ```ACCESS_KEY```, ```access_key``` and ```secret_key``` are required and ```role_arn``` must be omitted.
  - `queue_url` (string uri, required): The SQS queue destination URL.
  - `role_arn` (string): IAM role ARN. Required when ```connection_type``` is ```ROLE_ARN```.
  - `secret_key` (string): AWS secret access key. Required when ```connection_type``` is ```ACCESS_KEY```.
- `ConnectionConfig` (object): Connection configuration based on application_type.
  - oneOf:
    - `WebhookConnectionConfig`
    - `SplunkConnectionConfig`
    - `AwsSqsConnectionConfig`
    - `AwsS3ConnectionConfig`
    - `SecurityHubConnectionConfig`
    - `SyslogConnectionConfig`
  - (object): Connection configuration based on application_type.
- `SecurityHubConnectionConfig` (object): Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - `aws_account_id` (string, required, pattern `^[0-9]{12}$`): Your 12-digit AWS account ID. Cortex uses it to build the Security Hub product ARN (```arn:aws:securityhub:<region>:<account-id>:product/<account-id>/default```) and to populate the ```AwsAccountId``` field of each finding. Leading and trailing whitespace is trimmed.
  - `default_region` (string, required): The AWS region code where Security Hub is enabled, for example ```us-east-1``` or ```eu-west-1```. Findings are sent to this region when they cannot be routed to the affected asset's own region, and it is also the fallback region when a send to a regional endpoint fails. Must be a lowercase region code; uppercase values are rejected as an invalid region. Leading and trailing whitespace is trimmed.
  - `role_arn` (string, required, pattern `^arn:(aws|aws-cn|aws-us-gov):iam::\d{12}:role/[\w+=,.@-]+$`): ARN of an IAM role in your AWS account that has the ```securityhub:BatchImportFindings``` permission. Cortex assumes this role through web identity federation, so the role's trust policy must trust the Cortex service account identity. Leading and trailing whitespace is trimmed.
  - `security_hub_format` (string, default `ASFF`, enum: ASFF): The finding format. AWS Security Finding Format (```ASFF```) is the only supported value. The value is case-insensitive and is stored and returned as ```ASFF```; any other value is rejected. If omitted, defaults to ```ASFF```.
  - `send_by_asset_region` (boolean, default `false`): When ```true```, each finding is sent to the Security Hub region that matches the affected asset's AWS region; findings without an asset region are sent to ```default_region```. When ```false``` (the default), all findings are sent to ```default_region```.
- `SplunkConnectionConfig` (object): Enumerates the configuration parameters for splunk external applications
  - Enumerates the configuration parameters for splunk external applications
  - `auth_token` (string, required): HEC authentication token.
  - `hec_endpoint` (string uri, required): Splunk HTTP Event Collector (HEC) endpoint.
- `SyslogConnectionConfig` (object): Enumerates the configuration parameters for syslog external applications
  - Enumerates the configuration parameters for syslog external applications
  - `address` (string, required): IP address or fully qualified domain name (FQDN) of the syslog server.
  - `facility` (string, enum: FAC_KERNEL, FAC_USER, FAC_MAIL, FAC_SYSTEM, FAC_SECURITY, FAC_SYSLOG, FAC_PRINTER, FAC_NETWORK, FAC_UUCP, FAC_CLOCK, FAC_AUTH, FAC_FTP, FAC_NTP, FAC_LOG_AUDIT, FAC_LOG_ALERT, FAC_CLOCK2, FAC_LOCAL0, FAC_LOCAL1, FAC_LOCAL2, FAC_LOCAL3, FAC_LOCAL4, FAC_LOCAL5, FAC_LOCAL6, FAC_LOCAL7): One of the syslog standard facility values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
  - `port` (integer, required)
  - `protocol` (string, required, enum: UDP, TCP, TLS)
  - `security_info` (["object","null"]): TLS settings for the syslog connection. Required when ```protocol``` is ```TLS```, and not allowed for other protocols. Returned as ```null``` when TLS is not used.
    - `certificate_content` (string binary): Binary string of the certificate.
    - `certificate_name` (string): When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
    - `ignore_cert_errors` (boolean, default `false`): Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to true, logs will be forwarded even if the certificate contains errors.
- `WebhookConnectionConfig` (object): Enumerates the configuration parameters for webhook external applications
  - Enumerates the configuration parameters for webhook external applications
  - `headers` (object): Custom HTTP headers to include.
  - `http_method` (string, default `POST`, enum: POST, PUT)
  - `url` (string uri, required, pattern `^https://`): Webhook URL. Must start with ```https://```.

## Get External Application details by ID

> Retrieves an external application and returns its attributes. The meaning behind all attributes in this response could be found in the \`\`\`ExternalApplication\`\`\` schema. Sensitive \`\`\`connection\_config\`\`\` attributes are returned masked; for AWS Security Hub applications, this applies to \`\`\`role\_arn\`\`\` and \`\`\`aws\_account\_id\`\`\`.

[shared B0001 B0002]

Tag `External Applications`

**GET** `/platform/integration/v1/external-application/{application_type}/id/{application_id}` (getExternalApplicationById)
Path parameters: `application_id` (string, required): The unique identifier of the application.; `application_type` (string, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub, required): The application type of the specified application
Responses:
- 200: Application details retrieved successfully.
  - `ExternalApplicationResponse`
- 400: Bad request for external application get by id call
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 401: Unauthorized access
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 403: Unauthorized access due to lack of sufficient permissions
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 404: The External Applications APIs are not enabled for this tenant.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 500: Internal server error. A unified status for API communication type errors. The ```err_extra``` field contains an operation-specific summary.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (["string","null"]): Additional error details, if available

Schemas:
- `ExternalApplicationResponse` (object): Enumerates the various attributes of an external application response object
  - Enumerates the various attributes of an external application response object
  - `data` (object)
    - `application_id` (["string","integer"]): Unique identifier of the application. A UUID string for webhook, Splunk, AWS SQS, AWS S3, and AWS Security Hub applications; an integer for Syslog applications.
    - `application_type` (string, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub): The type of application instance.
    - `connection_config` (`ConnectionConfig`)
    - `created_at` (integer int64): Timestamp when the application was created.
    - `description` (string): Description of the application.
    - `last_error` (["string","null"]): Description summarizing that last known error for the given external application. ```null``` if the application has not reported an error.
    - `last_error_at` (["integer","null"] int64): Timestamp of the last error. ```null``` if the application has not reported an error.
    - `last_modified_by` (string): Identifier of the user or API key that last modified the application.
    - `modified_at` (integer int64): Timestamp of the last modification.
    - `name` (string, maxLength 256): Name of the application.
    - `status` (string, default `connected`, enum: connected, warning, disabled, error, in_progress, pending_authorization, authorization_failure, incomplete, pending): Current status of the application.
- `AwsS3ConnectionConfig` (object) S3ConnectionConfig.: Enumerates the configuration parameters for aws s3 external applications
  - Enumerates the configuration parameters for aws s3 external applications
  - `region` (string, required): AWS region where the S3 bucket resides
  - `role_arn` (string, required): Role ARN associated with the IAM role for S3 access
  - `roll_up_interval` (integer int32, default `60`, enum: 15, 30, 60, 180): Roll-up interval for metrics or data aggregation (in minutes)
  - `s3_uri` (string, required, pattern `^s3://.+/$`): Amazon S3 bucket URI. Must start with ```s3://``` and end with ```/```.
- `AwsSqsConnectionConfig` (object) SQSConnectionConfig.: Enumerates the configuration parameters for aws sqs external applications
  - Enumerates the configuration parameters for aws sqs external applications
  - `access_key` (string): AWS access key ID. Required when ```connection_type``` is ```ACCESS_KEY```.
  - `connection_type` (string, default `ROLE_ARN`, enum: ROLE_ARN, ACCESS_KEY): Authentication method for the SQS queue. When ```ROLE_ARN``` (the default), ```role_arn``` is required and ```access_key``` and ```secret_key``` must be omitted. When ```ACCESS_KEY```, ```access_key``` and ```secret_key``` are required and ```role_arn``` must be omitted.
  - `queue_url` (string uri, required): The SQS queue destination URL.
  - `role_arn` (string): IAM role ARN. Required when ```connection_type``` is ```ROLE_ARN```.
  - `secret_key` (string): AWS secret access key. Required when ```connection_type``` is ```ACCESS_KEY```.
- `ConnectionConfig` (object): Connection configuration based on application_type.
  - oneOf:
    - `WebhookConnectionConfig`
    - `SplunkConnectionConfig`
    - `AwsSqsConnectionConfig`
    - `AwsS3ConnectionConfig`
    - `SecurityHubConnectionConfig`
    - `SyslogConnectionConfig`
  - (object): Connection configuration based on application_type.
- `SecurityHubConnectionConfig` (object): Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
  - `aws_account_id` (string, required, pattern `^[0-9]{12}$`): Your 12-digit AWS account ID. Cortex uses it to build the Security Hub product ARN (```arn:aws:securityhub:<region>:<account-id>:product/<account-id>/default```) and to populate the ```AwsAccountId``` field of each finding. Leading and trailing whitespace is trimmed.
  - `default_region` (string, required): The AWS region code where Security Hub is enabled, for example ```us-east-1``` or ```eu-west-1```. Findings are sent to this region when they cannot be routed to the affected asset's own region, and it is also the fallback region when a send to a regional endpoint fails. Must be a lowercase region code; uppercase values are rejected as an invalid region. Leading and trailing whitespace is trimmed.
  - `role_arn` (string, required, pattern `^arn:(aws|aws-cn|aws-us-gov):iam::\d{12}:role/[\w+=,.@-]+$`): ARN of an IAM role in your AWS account that has the ```securityhub:BatchImportFindings``` permission. Cortex assumes this role through web identity federation, so the role's trust policy must trust the Cortex service account identity. Leading and trailing whitespace is trimmed.
  - `security_hub_format` (string, default `ASFF`, enum: ASFF): The finding format. AWS Security Finding Format (```ASFF```) is the only supported value. The value is case-insensitive and is stored and returned as ```ASFF```; any other value is rejected. If omitted, defaults to ```ASFF```.
  - `send_by_asset_region` (boolean, default `false`): When ```true```, each finding is sent to the Security Hub region that matches the affected asset's AWS region; findings without an asset region are sent to ```default_region```. When ```false``` (the default), all findings are sent to ```default_region```.
- `SplunkConnectionConfig` (object): Enumerates the configuration parameters for splunk external applications
  - Enumerates the configuration parameters for splunk external applications
  - `auth_token` (string, required): HEC authentication token.
  - `hec_endpoint` (string uri, required): Splunk HTTP Event Collector (HEC) endpoint.
- `SyslogConnectionConfig` (object): Enumerates the configuration parameters for syslog external applications
  - Enumerates the configuration parameters for syslog external applications
  - `address` (string, required): IP address or fully qualified domain name (FQDN) of the syslog server.
  - `facility` (string, enum: FAC_KERNEL, FAC_USER, FAC_MAIL, FAC_SYSTEM, FAC_SECURITY, FAC_SYSLOG, FAC_PRINTER, FAC_NETWORK, FAC_UUCP, FAC_CLOCK, FAC_AUTH, FAC_FTP, FAC_NTP, FAC_LOG_AUDIT, FAC_LOG_ALERT, FAC_CLOCK2, FAC_LOCAL0, FAC_LOCAL1, FAC_LOCAL2, FAC_LOCAL3, FAC_LOCAL4, FAC_LOCAL5, FAC_LOCAL6, FAC_LOCAL7): One of the syslog standard facility values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
  - `port` (integer, required)
  - `protocol` (string, required, enum: UDP, TCP, TLS)
  - `security_info` (["object","null"]): TLS settings for the syslog connection. Required when ```protocol``` is ```TLS```, and not allowed for other protocols. Returned as ```null``` when TLS is not used.
    - `certificate_content` (string binary): Binary string of the certificate.
    - `certificate_name` (string): When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
    - `ignore_cert_errors` (boolean, default `false`): Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to true, logs will be forwarded even if the certificate contains errors.
- `WebhookConnectionConfig` (object): Enumerates the configuration parameters for webhook external applications
  - Enumerates the configuration parameters for webhook external applications
  - `headers` (object): Custom HTTP headers to include.
  - `http_method` (string, default `POST`, enum: POST, PUT)
  - `url` (string uri, required, pattern `^https://`): Webhook URL. Must start with ```https://```.

## Delete an application

> Allows the user to delete an external application. Deletion is not permitted if the application is associated with an active notification rule.

[shared B0001 B0002]

Tag `External Applications`

**DELETE** `/platform/integration/v1/external-application/{application_type}/id/{application_id}` (deleteApplication)
Path parameters: `application_id` (string, required): The unique identifier of the application.; `application_type` (string, enum: syslog, webhook, splunk, aws_sqs, aws_s3, aws_security_hub, required): The application type of the specified application
Responses:
- 200: Successful deletion of External Application
  - `data` (object)
    - `message` (string): Confirmation message.
- 400: Bad request for external application delete call
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 401: Unauthorized access
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 403: Unauthorized access due to lack of sufficient permissions
  - `reply` (object)
    - `err_code` (integer)
    - `err_extra` (string)
    - `err_msg` (string)
- 404: The External Applications APIs are not enabled for this tenant.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (string): Additional error details
- 500: Internal server error. A unified status for API communication type errors. The ```err_extra``` field contains an operation-specific summary.
  - `data` (object)
    - `err_msg` (string): Error message describing the issue
    - `metadata` (object)
      - `err_code` (integer): HTTP error code
      - `err_extra` (["string","null"]): Additional error details, if available
