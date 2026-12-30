# System Management

Path: Cortex XSIAM APIs > Cortex Platform > System Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/system-management
Part: 3 of 4
## Get User Groups

> Retrieve a list of the current user emails associated with one or more user groups in your environment.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/rbac/get_user_group":
    post:
      tags:
      - System management
      summary: Get User Groups
      description: |-
        Retrieve a list of the current user emails associated with one or more user groups in your environment.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-rbac-get_user_group
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    group_names:
                      type: array
                      description: List of one or more user group names for which you want the associated users.
                      items:
                        type: string
              required:
              - request_data
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    description: JSON object containing the query result.
                    items:
                      type: object
                      properties:
                        group_name:
                          type: string
                          description: Name of the User Group.
                        description:
                          type: string
                          nullable: true
                          description: Description of the User Group, if available.
                        pretty_name:
                          type: string
                          description: Name of the User Group as it appears in the Management Console.
                        insert_time:
                          type: integer
                          description: Timestamp of when the User Group was created.
                        update_time:
                          type: integer
                          description: Timestamp of when the User Group was last updated.
                        user_email:
                          type: array
                          description: List of email addresses belonging to the users associated with the User Group.
                          items:
                            type: string
                        source:
                          type: string
                          description: Type of User Group.
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Set a User Role

> Add or remove one or more users from a role.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/rbac/set_user_role":
    post:
      tags:
      - System management
      summary: Set a User Role
      description: |-
        Add or remove one or more users from a role.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-rbac-set_user_role
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    user_emails:
                      type: array
                      description: List of one or more user emails of users you want to add to or remove from a role.
                      items:
                        type: string
                    role_name:
                      type: string
                      description: Name of the role you want to add a user to. Send an empty field to remove the user.
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: JSON object containing the query result.
                    properties:
                      update_count:
                        type: string
                        description: Number of updated users.
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Get Risk Score

> Retrieve the risk score of a specific user or endpoint in your environment, along with the reason for the score.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.

```yaml
paths:
  "/public_api/v1/get_risk_score":
    post:
      tags:
      - System management
      summary: Get Risk Score
      description: |-
        Retrieve the risk score of a specific user or endpoint in your environment, along with the reason for the score.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.
      operationId: post-public_api-v1-get_risk_score
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    id:
                      type: string
                      description: |-
                        Unique ID of a specific user or endpoint.

                        - User ID should be in the following format: `netBIOS/samAccount`
                        - Endpoint ID is the Cortex Agent ID.

                        You can only request one ID at a time.
                  required:
                  - id
              required:
              - request_data
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: JSON object containing the query result.
                    properties:
                      type:
                        type: string
                        description: 'Form of identification element.

                          '
                      id:
                        type: string
                        description: Identification value of the type field.
                      score:
                        type: integer
                        description: The score assigned to the type.
                      norm_risk_score:
                        type: integer
                        description: Normalization of the risk score.
                        minimum: 0
                        maximum: 1000
                      risk_level:
                        type: string
                        enum:
                        - LOW
                        - MED
                        - HIGH
                        description: The risk level.
                      reasons:
                        type: array
                        description: Details describing when and which case name affected the score.
                        items:
                          type: object
                          properties:
                            date created:
                              type: string
                            description:
                              type: string
                            severity:
                              type: string
                            status:
                              type: string
                            points:
                              type: integer
                      email:
                        type: string
                        description: Email address.
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Get Risky Users

> Retrieve a list of users with the highest risk score in your environment along with the reason affecting each score.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.

```yaml
paths:
  "/public_api/v1/get_risky_users":
    post:
      tags:
      - System management
      summary: Get Risky Users
      description: |-
        Retrieve a list of users with the highest risk score in your environment along with the reason affecting each score.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.
      operationId: post-public_api-v1-get_risky_users
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    description: JSON object containing the query result.
                    items:
                      type: object
                      properties:
                        type:
                          type: string
                          description: Form of identification element.
                        id:
                          type: string
                          description: Identification value of the type field.
                        score:
                          type: integer
                          description: The score assigned to the user.
                        norm_risk_score:
                          type: integer
                          description: Normalization of the risk score.
                          minimum: 0
                          maximum: 1000
                        risk_level:
                          type: string
                          enum:
                          - LOW
                          - MED
                          - HIGH
                          description: The risk level.
                        reasons:
                          type: array
                          description: Details describing when and which case name affected the user score.
                          items:
                            type: object
                            properties:
                              date created:
                                type: string
                              description:
                                type: string
                              severity:
                                type: string
                              status:
                                type: string
                              points:
                                type: integer
                        email:
                          type: string
                          description: Email address.
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '404':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

