# Cases

Path: Cortex AgentiX APIs > Cortex Agentix > Cases
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/cases
Part: 3 of 3
## Get War Room entries

> Get the War Room entries for a specific case or alert. You can filter by timestamp, ID, and tags. You can also choose which type of entries you want to retrieve (notes, chat, attachments...).\
> The response depends on what type of entry you choose to retrieve.\
> \
> Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**

```yaml
paths:
  "/public_api/v1/entries/get":
    post:
      tags:
      - Cases
      summary: Get War Room entries
      description: |-
        Get the War Room entries for a specific case or alert. You can filter by timestamp, ID, and tags. You can also choose which type of entries you want to retrieve (notes, chat, attachments...).
        The response depends on what type of entry you choose to retrieve.

        Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
      operationId: post-public_api-v1-entries-get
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
                id:
                  type: string
                  description: "The ID of the case or alert you want to get the War Room entries of. For a case ID, prepend \"CASE-\" to the case ID. \nFor example, if the case ID is 3, the value of `id` should be `CASE-3`.\nFor alert IDs, just put the ID. For example, if the alert ID is 3, the value of `id` should be `3`."
                filter:
                  type: object
                  properties:
                    firstID:
                      type: string
                      description: Return results starting from the investigation ID in `firstID` until the last investigation ID.
                    lastID:
                      type: string
                      description: Return results starting from the first investigation ID until the investigation ID in `lastID`.
                    pagesize:
                      type: integer
                      description: 'Filter the results by the number of entries you want returned. `"pagesize": 0` returns all the results.'
                    fromTime:
                      type: string
                      description: RFC3339 timestamp. Filter results from the time the entry is created until the latest entry.
                    categories:
                      type: array
                      description: |-
                        The categories you want to filter and the results you want to receive:
                        - `tags`: Tags added to the investigation.
                        - `chats`: Communication between team members in the form of chat messages.
                        - `notes`: Any entries marked as notes.
                        - `attachments`: Any files uploaded to the War Room in a playbook, script, or by the analyst.
                        - `incidentInfo`: The case history.
                        - `commandAndResults`: Command and return the result of the command.
                        - `playbookTaskResult`: Return the task result.
                        - `playbookTaskStartAndDone`: Task and return the task result.
                        - `playbookErrors`: When there are no playbook errors, the response returned is `0`.
                      items:
                        type: string
                        enum:
                        - tags
                        - chats
                        - notes
                        - attachments
                        - incidentInfo
                        - commandAndResults
                        - playbookTaskResult
                        - playbookTaskStartAndDone
                        - playbookErrors
                    tags:
                      type: array
                      description: If using the filter category of `tags`, include the tags you want to filter by.
                      items:
                        type: string
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  total:
                    type: integer
                  data:
                    type: array
                    items:
                      type: object
                      properties:
                        id:
                          type: string
                        modified:
                          type: string
                        created:
                          type: string
                        user:
                          type: string
                        parentContent:
                          type: string
                        contents:
                          type: string
                        format:
                          type: string
                        investigationId:
                          type: string
                        category:
                          type: string
                        isTodo:
                          type: boolean
                        tags:
                          type: array
                          items:
                            type: string
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Payment Required
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden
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

## Add War Room entries

> Add an entry to the cases or alert War Room, including data.\
> Note: This endpoint only adds entries to existing War Rooms; it does not create them. Ensure that the War Room already exists before making this request.\
> \
> Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**

```yaml
paths:
  "/public_api/v1/entries/insert":
    post:
      tags:
      - Cases
      summary: Add War Room entries
      description: |-
        Add an entry to the cases or alert War Room, including data.
        Note: This endpoint only adds entries to existing War Rooms; it does not create them. Ensure that the War Room already exists before making this request.

        Required license: **Cortex AgentiX Enterprise** or **Cortex AgentiX Base**
      operationId: post-public_api-v1-entries-insert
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
                id:
                  type: string
                  description: "The ID of the case or issue for which you want to add a War Room entry. For a case ID, prepend \"CASE-\" to the case ID. \nFor example, if the case ID is 3, the value of `id` should be `CASE-3`.\nFor alert IDs, just put the ID. For example, if the alert ID is 3, the value of `id` should be `3`."
                data:
                  type: string
                  description: The data you want to add or the command you want to run in the War Room.
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                  version:
                    type: integer
                  cacheVersn:
                    type: integer
                  modified:
                    type: string
                  sizeInBytes:
                    type: integer
                  type:
                    type: integer
                  created:
                    type: string
                  incidentCreationTime:
                    type: string
                  investigationCreationTime:
                    type: string
                  retryTime:
                    type: string
                  user:
                    type: string
                  errorSource:
                    type: string
                  contents:
                    type: string
                  format:
                    type: string
                  investigationId:
                    type: string
                  file:
                    type: string
                  fileID:
                    type: string
                  parentId:
                    type: string
                  pinned:
                    type: boolean
                  fileMetadata:
                    nullable: true
                  parentContent:
                    nullable: true
                  parentEntryTruncated:
                    type: boolean
                  system:
                    type: string
                  reputations:
                    nullable: true
                  category:
                    type: string
                  note:
                    type: boolean
                  isTodo:
                    type: boolean
                  tags:
                    nullable: true
                  tagsRaw:
                    nullable: true
                  startDate:
                    type: string
                  times:
                    type: integer
                  recurrent:
                    type: boolean
                  endingDate:
                    type: string
                  timezoneOffset:
                    type: integer
                  cronView:
                    type: boolean
                  scheduled:
                    type: boolean
                  scheduledEntryGuid:
                    type: string
                  entryTask:
                    nullable: true
                  taskId:
                    type: string
                  playbookId:
                    type: string
                  reputationSize:
                    type: integer
                  contentsSize:
                    type: integer
                  brand:
                    type: string
                  InstanceID:
                    type: string
                  IndicatorTimeline:
                    nullable: true
                  Relationships:
                    nullable: true
                  mirrored:
                    type: boolean
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Payment Required
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden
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
