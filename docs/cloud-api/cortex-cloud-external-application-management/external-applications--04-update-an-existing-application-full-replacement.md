# External Applications

Path: Cortex Cloud APIs > Cortex Cloud External Application Management > External Applications
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-cloud-external-application-management/external-applications
Part: 4 of 6
## Update an existing application (full replacement)

````yaml
security:
- Authorization: []
components:
  securitySchemes:
    Authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key. The key must have the RBAC permissions listed in the API description.
  schemas:
    ExternalApplicationRequest:
      type: object
      description: Enumerates the parameters for an external application request object
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - name
          - application_type
          - connection_config
          properties:
            name:
              type: string
              minLength: 1
              maxLength: 256
              description: Name of the application.
            description:
              type: string
              maxLength: 512
              description: Description of the application.
            application_type:
              type: string
              enum:
              - syslog
              - webhook
              - splunk
              - aws_sqs
              - aws_s3
              - aws_security_hub
              description: The type of application instance.
            connection_config:
              "$ref": "#/components/schemas/ConnectionConfig"
    ConnectionConfig:
      type: object
      description: Connection configuration based on application_type.
      oneOf:
      - "$ref": "#/components/schemas/WebhookConnectionConfig"
      - "$ref": "#/components/schemas/SplunkConnectionConfig"
      - "$ref": "#/components/schemas/AwsSqsConnectionConfig"
      - "$ref": "#/components/schemas/AwsS3ConnectionConfig"
      - "$ref": "#/components/schemas/SecurityHubConnectionConfig"
      - "$ref": "#/components/schemas/SyslogConnectionConfig"
    WebhookConnectionConfig:
      title: WebhookConnectionConfig
      description: Enumerates the configuration parameters for webhook external applications
      type: object
      required:
      - url
      properties:
        url:
          type: string
          format: uri
          pattern: "^https://"
          description: Webhook URL. Must start with ```https://```.
        http_method:
          type: string
          enum:
          - POST
          - PUT
          default: POST
        headers:
          type: object
          description: Custom HTTP headers to include.
    SplunkConnectionConfig:
      title: SplunkConnectionConfig
      description: Enumerates the configuration parameters for splunk external applications
      type: object
      properties:
        hec_endpoint:
          type: string
          format: uri
          description: Splunk HTTP Event Collector (HEC) endpoint.
        auth_token:
          type: string
          description: HEC authentication token.
      required:
      - hec_endpoint
      - auth_token
    AwsSqsConnectionConfig:
      title: SQSConnectionConfig
      type: object
      description: Enumerates the configuration parameters for aws sqs external applications
      properties:
        queue_url:
          type: string
          format: uri
          description: The SQS queue destination URL.
        access_key:
          type: string
          description: AWS access key ID. Required when ```connection_type``` is ```ACCESS_KEY```.
        secret_key:
          type: string
          description: AWS secret access key. Required when ```connection_type``` is ```ACCESS_KEY```.
        role_arn:
          type: string
          description: IAM role ARN. Required when ```connection_type``` is ```ROLE_ARN```.
        connection_type:
          type: string
          enum:
          - ROLE_ARN
          - ACCESS_KEY
          default: ROLE_ARN
          description: Authentication method for the SQS queue. When ```ROLE_ARN``` (the default), ```role_arn``` is required and ```access_key``` and ```secret_key``` must be omitted. When ```ACCESS_KEY```, ```access_key``` and ```secret_key``` are required and ```role_arn``` must be omitted.
      required:
      - queue_url
    AwsS3ConnectionConfig:
      title: S3ConnectionConfig
      type: object
      description: Enumerates the configuration parameters for aws s3 external applications
      properties:
        s3_uri:
          type: string
          pattern: "^s3://.+/$"
          description: Amazon S3 bucket URI. Must start with ```s3://``` and end with ```/```.
        region:
          type: string
          description: AWS region where the S3 bucket resides
        role_arn:
          type: string
          description: Role ARN associated with the IAM role for S3 access
        roll_up_interval:
          type: integer
          format: int32
          description: Roll-up interval for metrics or data aggregation (in minutes)
          enum:
          - 15
          - 30
          - 60
          - 180
          default: 60
      required:
      - s3_uri
      - region
      - role_arn
    SecurityHubConnectionConfig:
      title: SecurityHubConnectionConfig
      type: object
      description: Enumerates the configuration parameters for AWS Security Hub external applications. Cortex forwards issues to Security Hub as findings in the AWS Security Finding Format (ASFF); ```security_hub_format``` is optional and defaults to ```ASFF```. Cortex authenticates by assuming the IAM role in ```role_arn``` through web identity federation, so the role's trust policy must trust the Cortex service account identity. Security Hub applications can be attached only to notification rules with the ```alert``` (Issues) forward type. In list and get-by-ID responses, ```role_arn``` and ```aws_account_id``` are returned masked.
      properties:
        default_region:
          type: string
          description: The AWS region code where Security Hub is enabled, for example ```us-east-1``` or ```eu-west-1```. Findings are sent to this region when they cannot be routed to the affected asset's own region, and it is also the fallback region when a send to a regional endpoint fails. Must be a lowercase region code; uppercase values are rejected as an invalid region. Leading and trailing whitespace is trimmed.
        send_by_asset_region:
          type: boolean
          default: false
          description: When ```true```, each finding is sent to the Security Hub region that matches the affected asset's AWS region; findings without an asset region are sent to ```default_region```. When ```false``` (the default), all findings are sent to ```default_region```.
        role_arn:
          type: string
          pattern: "^arn:(aws|aws-cn|aws-us-gov):iam::\\d{12}:role/[\\w+=,.@-]+$"
          description: ARN of an IAM role in your AWS account that has the ```securityhub:BatchImportFindings``` permission. Cortex assumes this role through web identity federation, so the role's trust policy must trust the Cortex service account identity. Leading and trailing whitespace is trimmed.
        aws_account_id:
          type: string
          pattern: "^[0-9]{12}$"
          description: Your 12-digit AWS account ID. Cortex uses it to build the Security Hub product ARN (```arn:aws:securityhub:<region>:<account-id>:product/<account-id>/default```) and to populate the ```AwsAccountId``` field of each finding. Leading and trailing whitespace is trimmed.
        security_hub_format:
          type: string
          enum:
          - ASFF
          default: ASFF
          description: The finding format. AWS Security Finding Format (```ASFF```) is the only supported value. The value is case-insensitive and is stored and returned as ```ASFF```; any other value is rejected. If omitted, defaults to ```ASFF```.
      required:
      - default_region
      - role_arn
      - aws_account_id
    SyslogConnectionConfig:
      title: SyslogConnectionConfig
      description: Enumerates the configuration parameters for syslog external applications
      type: object
      properties:
        port:
          type: integer
        protocol:
          type: string
          enum:
          - UDP
          - TCP
          - TLS
        facility:
          type: string
          enum:
          - FAC_KERNEL
          - FAC_USER
          - FAC_MAIL
          - FAC_SYSTEM
          - FAC_SECURITY
          - FAC_SYSLOG
          - FAC_PRINTER
          - FAC_NETWORK
          - FAC_UUCP
          - FAC_CLOCK
          - FAC_AUTH
          - FAC_FTP
          - FAC_NTP
          - FAC_LOG_AUDIT
          - FAC_LOG_ALERT
          - FAC_CLOCK2
          - FAC_LOCAL0
          - FAC_LOCAL1
          - FAC_LOCAL2
          - FAC_LOCAL3
          - FAC_LOCAL4
          - FAC_LOCAL5
          - FAC_LOCAL6
          - FAC_LOCAL7
          description: One of the syslog standard facility values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
        address:
          type: string
          description: IP address or fully qualified domain name (FQDN) of the syslog server.
        security_info:
          type:
          - object
          - 'null'
          description: TLS settings for the syslog connection. Required when ```protocol``` is ```TLS```, and not allowed for other protocols. Returned as ```null``` when TLS is not used.
          properties:
            certificate_name:
              type: string
              description: When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
            ignore_cert_errors:
              type: boolean
              default: false
              description: Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to true, logs will be forwarded even if the certificate contains errors.
            certificate_content:
              type: string
              format: binary
              description: Binary string of the certificate.
      required:
      - port
      - protocol
      - address
    ExternalApplicationResponse:
      type: object
      description: Enumerates the various attributes of an external application response object
      properties:
        data:
          type: object
          properties:
            application_id:
              type:
              - string
              - integer
              description: Unique identifier of the application. A UUID string for webhook, Splunk, AWS SQS, AWS S3, and AWS Security Hub applications; an integer for Syslog applications.
              readOnly: true
            name:
              type: string
              maxLength: 256
              description: Name of the application.
            description:
              type: string
              description: Description of the application.
            status:
              type: string
              enum:
              - connected
              - warning
              - disabled
              - error
              - in_progress
              - pending_authorization
              - authorization_failure
              - incomplete
              - pending
              description: Current status of the application.
              readOnly: true
              default: connected
            created_at:
              type: integer
              format: int64
              description: Timestamp when the application was created.
              readOnly: true
            last_modified_by:
              type: string
              description: Identifier of the user or API key that last modified the application.
              readOnly: true
            last_error:
              type:
              - string
              - 'null'
              description: Description summarizing that last known error for the given external application. ```null``` if the application has not reported an error.
              readOnly: true
            last_error_at:
              type:
              - integer
              - 'null'
              format: int64
              description: Timestamp of the last error. ```null``` if the application has not reported an error.
              readOnly: true
            modified_at:
              type: integer
              format: int64
              description: Timestamp of the last modification.
              readOnly: true
            application_type:
              type: string
              enum:
              - syslog
              - webhook
              - splunk
              - aws_sqs
              - aws_s3
              - aws_security_hub
              description: The type of application instance.
            connection_config:
              "$ref": "#/components/schemas/ConnectionConfig"
  responses:
    ExternalApplicationEditedBadRequest:
      description: 'Bad request for external application update call. Errors here could come from validations of input, egress failures, test connection issues, and more. For AWS Security Hub applications, ```connection_config``` validation errors include: ```Missing required field ''<field>'' in connection_config for Security Hub application```, ```Invalid AWS region ''<value>'' in Security Hub connection_config```, ```Invalid role ARN format for Security Hub ROLE_ARN authentication in connection_config```, ```Invalid aws_account_id ''<value>'': must be a 12-digit AWS account ID```, and ```security_hub_format only accepts ''ASFF'' in Security Hub connection_config```.'
      content:
        application/json:
          schema:
            type: object
            properties:
              data:
                type: object
                properties:
                  err_msg:
                    type: string
                    description: Error message describing the issue
                  metadata:
                    type: object
                    properties:
                      err_extra:
                        type: string
                        description: Additional error details
                      err_code:
                        type: integer
                        description: HTTP error code
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              reply:
                type: object
                properties:
                  err_msg:
                    type: string
                  err_extra:
                    type: string
                  err_code:
                    type: integer
    UnauthorizedImproperPermissions:
      description: Unauthorized access due to lack of sufficient permissions
      content:
        application/json:
          schema:
            type: object
            properties:
              reply:
                type: object
                properties:
                  err_msg:
                    type: string
                  err_extra:
                    type: string
                  err_code:
                    type: integer
    ExternalApplicationNotSupported:
      description: The External Applications APIs are not enabled for this tenant.
      content:
        application/json:
          schema:
            type: object
            properties:
              data:
                type: object
                properties:
                  err_msg:
                    type: string
                    description: Error message describing the issue
                  metadata:
                    type: object
                    properties:
                      err_extra:
                        type: string
                        description: Additional error details
                      err_code:
                        type: integer
                        description: HTTP error code
    InternalError:
      description: Internal server error. A unified status for API communication type errors. The ```err_extra``` field contains an operation-specific summary.
      content:
        application/json:
          schema:
            type: object
            properties:
              data:
                type: object
                properties:
                  err_msg:
                    type: string
                    description: Error message describing the issue
                  metadata:
                    type: object
                    properties:
                      err_extra:
                        type:
                        - string
                        - 'null'
                        description: Additional error details, if available
                      err_code:
                        type: integer
                        description: HTTP error code
paths:
  "/platform/integration/v1/external-application/{application_id}":
    put:
      summary: Update an existing application (full replacement)
      operationId: updateApplication
      description: Allows the user to edit an external application and specify its new attributes. To see the possible ```application_type``` values, please check the relevant enum in the ```ExternalApplication``` schema for additional information. The ```connection_config``` attribute is where a user would define AWS SQS, AWS S3, AWS Security Hub, Splunk, Syslog, and webhook configurations; the required formats for these fields are documented in the respective schemas that are linked to the base ```ConnectionConfig``` schema. Please ensure that you have setup the proper egress configurations on the Cortex Gateway; this API verifies the new connection against the egress configurations specified for the given tenant. AWS Security Hub applications don't require an egress configuration, because Security Hub endpoints are AWS-owned and already allowed. If assistance is required, please utilize the cue on the UI menu for creating a new external application configuration.
      parameters:
      - name: application_id
        in: path
        description: 'The unique identifier of the application: a UUID for webhook, Splunk, AWS SQS, AWS S3, and AWS Security Hub applications, or the integer ID for Syslog applications.'
        required: true
        schema:
          type: string
      tags:
      - External Applications
      requestBody:
        description: 'Application object to update. Must include all non-readOnly required fields: ```name```,```application_type```,```connection_config```. Please note that one cannot update the ```application_type``` of an existing external application; this field must stay constant.'
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/ExternalApplicationRequest"
      responses:
        '200':
          description: Application updated successfully.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ExternalApplicationResponse"
        '400':
          "$ref": "#/components/responses/ExternalApplicationEditedBadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/UnauthorizedImproperPermissions"
        '404':
          "$ref": "#/components/responses/ExternalApplicationNotSupported"
        '500':
          "$ref": "#/components/responses/InternalError"
````

