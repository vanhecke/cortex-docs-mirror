# Integrations

Path: Cortex XSIAM APIs > Integrations
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/integrations/integrations
Part: 4 of 5
## Fetch a integration instance's execution history

> For integrations that fetch incidents or indicators in predefined intervals, fetch the execution history for the specified integration instance.\
> \
> **Note:** The `lastRun` field in each history entry is a serialized JSON string representing internal integration state. This field has a size limitation and may be truncated for integrations with large state objects. When truncated, the value may not be valid JSON. Do not rely on parsing `lastRun` for production monitoring workflows.

```yaml
paths:
  "/xsoar/public/v1/settings/integration/fetch-history":
    post:
      summary: Fetch a integration instance's execution history
      tags:
      - Integrations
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
                        version:
                          type: integer
                        cacheVersn:
                          type: integer
                        modified:
                          type: string
                        sizeInBytes:
                          type: integer
                        brand:
                          type: string
                        instance:
                          type: string
                        incidentsPulled:
                          type: integer
                        indicatorsPulled:
                          type: integer
                        eventsPulled:
                          type: integer
                        assetsPulled:
                          type: integer
                        type:
                          type: integer
                        incidentsDropped:
                          type: integer
                        lastPullTime:
                          type: string
                        lastError:
                          type: string
                        lastIngestionDuration:
                          type: integer
                        fetchDuration:
                          type: integer
                        creation_time:
                          type: string
                        sum_hour:
                          type: integer
                          description: Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last hour.
                        sum_day:
                          type: integer
                          description: Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 24 hours.
                        sum_week:
                          type: integer
                          description: Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 7 days.
                        status:
                          type: string
                        lastRun:
                          type: string
                          description: A serialized JSON string containing the integration instance's internal fetch state. This field has a size limitation and may be truncated, resulting in invalid JSON.
                  instance:
                    type: string
                  brand:
                    type: string
      operationId: post-xsoar-public-v1-settings-integration-fetch-history
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
      description: |-
        For integrations that fetch incidents or indicators in predefined intervals, fetch the execution history for the specified integration instance.

        **Note:** The `lastRun` field in each history entry is a serialized JSON string representing internal integration state. This field has a size limitation and may be truncated for integrations with large state objects. When truncated, the value may not be valid JSON. Do not rely on parsing `lastRun` for production monitoring workflows.
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                brand:
                  type: string
                  description: Integration name
                instance:
                  type: string
                  description: Instance name
        description: Request payload.
```

## Create an instance of an integration

```yaml
paths:
  "/xsoar/public/v1/settings/integration":
    put:
      summary: Create an instance of an integration
      tags:
      - Integrations
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  assetsFetchInterval:
                    type: integer
                  brand:
                    type: string
                  cacheVersn:
                    type: integer
                  canSample:
                    type: boolean
                  category:
                    type: string
                  cmdline:
                    type: string
                  commandsPermissions:
                    type: object
                    nullable: true
                  configtypes:
                    type: object
                    nullable: true
                  configuration:
                    type: object
                    properties:
                      brand:
                        type: string
                      cacheVersn:
                        type: integer
                      canGetSamples:
                        type: boolean
                      category:
                        type: string
                      commitMessage:
                        type: string
                      configuration:
                        type: object
                        nullable: true
                      definitionId:
                        type: string
                      description:
                        type: string
                      detailedDescription:
                        type: string
                      display:
                        type: string
                      fromServerVersion:
                        type: string
                      hidden:
                        type: boolean
                      icon:
                        type: string
                      id:
                        type: string
                      integrationScript:
                        type: object
                        properties:
                          commands:
                            type: array
                            items:
                              type: object
                              properties: {}
                          dockerImage:
                            type: string
                          feed:
                            type: boolean
                          isFetch:
                            type: boolean
                          isFetchAssets:
                            type: boolean
                          isFetchCredentials:
                            type: boolean
                          isFetchEvents:
                            type: boolean
                          isFetchSamples:
                            type: boolean
                          isMappable:
                            type: boolean
                          isRemoteSyncIn:
                            type: boolean
                          isRemoteSyncOut:
                            type: boolean
                          longRunning:
                            type: boolean
                          longRunningPortMapping:
                            type: boolean
                          resetContext:
                            type: boolean
                          runOnce:
                            type: boolean
                          subtype:
                            type: string
                          type:
                            type: string
                      itemVersion:
                        type: string
                      modified:
                        type: string
                      name:
                        type: string
                      packID:
                        type: string
                      packName:
                        type: string
                      prevName:
                        type: string
                      primaryTerm:
                        type: integer
                      propagationLabels:
                        type: array
                        items:
                          type: object
                          properties: {}
                      sequenceNumber:
                        type: integer
                      shouldCommit:
                        type: boolean
                      sizeInBytes:
                        type: integer
                      toServerVersion:
                        type: string
                      vcShouldIgnore:
                        type: boolean
                      vcShouldKeepItemLegacyProdMachine:
                        type: boolean
                      version:
                        type: integer
                  configvalues:
                    type: object
                    properties: {}
                  data:
                    type: object
                    nullable: true
                  debugMode:
                    type: boolean
                  defaultIgnore:
                    type: boolean
                  definitionId:
                    type: string
                  displayPassword:
                    type: string
                  enabled:
                    type: string
                  engine:
                    type: string
                  engineGroup:
                    type: string
                  eventFetchInterval:
                    type: integer
                  executable:
                    type: string
                  fromServerVersion:
                    type: string
                  hidden:
                    type: boolean
                  hybrid:
                    type: boolean
                  id:
                    type: string
                  incidentFetchInterval:
                    type: integer
                  incomingMapperId:
                    type: string
                  integrationLogLevel:
                    type: string
                  isBuiltin:
                    type: boolean
                  isFetchSamples:
                    type: boolean
                  isIntegrationScript:
                    type: boolean
                  isSystemIntegration:
                    type: boolean
                  islongRunning:
                    type: boolean
                  itemVersion:
                    type: string
                  longRunningId:
                    type: string
                  mappable:
                    type: boolean
                  mappingId:
                    type: string
                  modified:
                    type: string
                  name:
                    type: string
                  outgoingMapperId:
                    type: string
                  packID:
                    type: string
                  packName:
                    type: string
                  passwordProtected:
                    type: boolean
                  path:
                    type: string
                  prevName:
                    type: string
                  primaryTerm:
                    type: integer
                  propagationLabels:
                    type: array
                    items:
                      type: string
                  remoteSync:
                    type: boolean
                  remoteSyncableIn:
                    type: boolean
                  remoteSyncableOut:
                    type: boolean
                  sequenceNumber:
                    type: integer
                  servicesID:
                    type: string
                  sizeInBytes:
                    type: integer
                  toServerVersion:
                    type: string
                  version:
                    type: integer
      operationId: put-xsoar-public-v1-settings-integration
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
      description: Create a new instance of an integration.
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: Instance name
                id:
                  type: string
                engine:
                  type: string
                engineGroup:
                  type: string
                defaultIgnore:
                  type: boolean
                configuration:
                  type: object
                  properties:
                    display:
                      type: string
                    canGetSamples:
                      type: boolean
                    packName:
                      type: string
                    itemVersion:
                      type: string
                    sizeInBytes:
                      type: integer
                    brand:
                      type: string
                    modified:
                      type: string
                    shouldCommit:
                      type: boolean
                    hidden:
                      type: boolean
                    sequenceNumber:
                      type: integer
                    fromServerVersion:
                      type: string
                    propagationLabels:
                      type: array
                      items:
                        type: object
                    name:
                      type: string
                    detailedDescription:
                      type: string
                    primaryTerm:
                      type: integer
                    definitionId:
                      type: string
                    vcShouldKeepItemLegacyProdMachine:
                      type: boolean
                    commitMessage:
                      type: string
                    vcShouldIgnore:
                      type: boolean
                    packID:
                      type: string
                    configuration:
                      nullable: true
                    version:
                      type: integer
                    icon:
                      type: string
                    toServerVersion:
                      type: string
                    id:
                      type: string
                    cacheVersn:
                      type: integer
                    description:
                      type: string
                    category:
                      type: string
                    prevName:
                      type: string
                    integrationScript:
                      type: object
                      properties:
                        resetContext:
                          type: boolean
                        isRemoteSyncOut:
                          type: boolean
                        longRunning:
                          type: boolean
                        commands:
                          type: array
                          items:
                            type: object
                        isFetchEvents:
                          type: boolean
                        longRunningPortMapping:
                          type: boolean
                        script:
                          type: string
                        isFetchCredentials:
                          type: boolean
                        runOnce:
                          type: boolean
                        isRemoteSyncIn:
                          type: boolean
                        isFetch:
                          type: boolean
                        isFetchAssets:
                          type: boolean
                        isMappable:
                          type: boolean
                        isFetchSamples:
                          type: boolean
                        subtype:
                          type: string
                        type:
                          type: string
                        dockerImage:
                          type: string
                        feed:
                          type: boolean
                    instances:
                      type: array
                      items:
                        type: object
                enabled:
                  type: string
                propagationLabels:
                  type: array
                  items:
                    type: string
                data:
                  type: array
                  items:
                    type: object
                    properties:
                      defaultValue:
                        type: string
                      display:
                        type: string
                      displayPassword:
                        type: string
                      hasvalue:
                        type: boolean
                      hidden:
                        type: boolean
                      hiddenPassword:
                        type: boolean
                      hiddenUsername:
                        type: boolean
                      info:
                        type: string
                      name:
                        type: string
                      options:
                        type: string
                        nullable: true
                      required:
                        type: integer
                      type:
                        type: string
                      value:
                        type: string
                brand:
                  type: string
                canSample:
                  type: boolean
                category:
                  type: string
                version:
                  type: integer
                isIntegrationScript:
                  type: boolean
                isLongRunning:
                  type: boolean
                passwordProtected:
                  type: boolean
                mappingId:
                  type: string
                incomingMapperId:
                  type: string
                outgoingMapperId:
                  type: string
                resetContext:
                  type: boolean
                integrationLogLevel:
                  type: string
        description: Request payload.
```

