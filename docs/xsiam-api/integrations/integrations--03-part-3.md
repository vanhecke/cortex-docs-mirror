# Integrations

Path: Cortex XSIAM APIs > Integrations
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/integrations/integrations
Part: 3 of 5
```yaml
paths:
  "/xsoar/public/v1/settings/integration/search":
    post:
      summary: Get details on integration instances, engines, and health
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
                  configurations:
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
                        sequenceNumber:
                          type: integer
                        primaryTerm:
                          type: integer
                        modified:
                          type: string
                        sizeInBytes:
                          type: integer
                        sortValues:
                          type: array
                          items:
                            type: string
                        packID:
                          type: string
                        packName:
                          type: string
                        itemVersion:
                          type: string
                        fromServerVersion:
                          type: string
                        toServerVersion:
                          type: string
                        propagationLabels:
                          type: array
                          items:
                            type: object
                            properties: {}
                        packPropagationLabels:
                          type: array
                          items:
                            type: string
                        definitionId:
                          type: string
                        vcShouldIgnore:
                          type: boolean
                        vcShouldKeepItemLegacyProdMachine:
                          type: boolean
                        commitMessage:
                          type: string
                        shouldCommit:
                          type: boolean
                        name:
                          type: string
                        prevName:
                          type: string
                        display:
                          type: string
                        brand:
                          type: string
                        category:
                          type: string
                        icon:
                          type: string
                        image:
                          type: string
                        description:
                          type: string
                        detailedDescription:
                          type: string
                        configuration:
                          type: array
                          items:
                            type: object
                            properties:
                              display:
                                type: string
                              displayPassword:
                                type: string
                              name:
                                type: string
                              defaultValue:
                                type: string
                              type:
                                type: integer
                              required:
                                type: boolean
                              hidden:
                                type: boolean
                              hiddenUsername:
                                type: boolean
                              hiddenPassword:
                                type: boolean
                              options:
                                type: array
                                items:
                                  type: string
                                nullable: true
                              info:
                                type: string
                        integrationScript:
                          type: object
                          properties:
                            script:
                              type: string
                            type:
                              type: string
                            commands:
                              type: array
                              items:
                                type: object
                                properties:
                                  name:
                                    type: string
                                  deprecated:
                                    type: boolean
                                  arguments:
                                    type: array
                                    items:
                                      type: object
                                      properties:
                                        name:
                                          type: string
                                        required:
                                          type: boolean
                                        deprecated:
                                          type: boolean
                                        hidden:
                                          type: boolean
                                        default:
                                          type: boolean
                                        secret:
                                          type: boolean
                                        description:
                                          type: string
                                        defaultValue:
                                          type: string
                                        type:
                                          type: string
                                  outputs:
                                    type: object
                                    nullable: true
                                  important:
                                    type: object
                                    nullable: true
                                  description:
                                    type: string
                                  execution:
                                    type: boolean
                                  cartesian:
                                    type: boolean
                                  hidden:
                                    type: boolean
                                  docsHidden:
                                    type: boolean
                                  sensitive:
                                    type: boolean
                                  timeout:
                                    type: integer
                                  permitted:
                                    type: boolean
                                  indicatorAction:
                                    type: boolean
                                  definitionId:
                                    type: string
                                  gomAction:
                                    type: boolean
                                  polling:
                                    type: boolean
                            dockerImage:
                              type: string
                            nativeImage:
                              type: array
                              items:
                                type: string
                            isFetch:
                              type: boolean
                            isFetchEvents:
                              type: boolean
                            isFetchAssets:
                              type: boolean
                            feed:
                              type: boolean
                            isFetchCredentials:
                              type: boolean
                            runOnce:
                              type: boolean
                            longRunning:
                              type: boolean
                            longRunningPortMapping:
                              type: boolean
                            subtype:
                              type: string
                            isMappable:
                              type: boolean
                            isRemoteSyncIn:
                              type: boolean
                            isRemoteSyncOut:
                              type: boolean
                            isFetchSamples:
                              type: boolean
                            resetContext:
                              type: boolean
                        system:
                          type: boolean
                        hidden:
                          type: boolean
                        canGetSamples:
                          type: boolean
                  engines:
                    type: object
                    properties:
                      engines:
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
                            sequenceNumber:
                              type: integer
                            primaryTerm:
                              type: integer
                            modified:
                              type: string
                            sizeInBytes:
                              type: integer
                            sortValues:
                              type: array
                              items:
                                type: string
                            packID:
                              type: string
                            packName:
                              type: string
                            itemVersion:
                              type: string
                            fromServerVersion:
                              type: string
                            toServerVersion:
                              type: string
                            definitionId:
                              type: string
                            prevName:
                              type: string
                            name:
                              type: string
                            allowOnTenant:
                              type: boolean
                            locked:
                              type: boolean
                            lastSeen:
                              type: string
                            firstSeen:
                              type: string
                            lastConnectedApp:
                              type: string
                            lastDisconnect:
                              type: string
                            serviceName:
                              type: string
                            host:
                              type: string
                            user:
                              type: string
                            pkgType:
                              type: string
                            pkgName:
                              type: string
                            config:
                              type: string
                            baseUrl:
                              type: string
                            engineGroup:
                              type: string
                            protocolVersion:
                              type: string
                            os:
                              type: string
                            demistoVersion:
                              type: string
                            buildVersion:
                              type: string
                            md5:
                              type: string
                            underUpgrade:
                              type: boolean
                            tenantNames:
                              type: object
                              nullable: true
                            workers:
                              type: integer
                            isDefault:
                              type: boolean
                            isLegacy:
                              type: boolean
                            packageFileHash:
                              type: string
                            pyramidAPIEncryptedAuthenticationHeader:
                              type: string
                            pyramidAPIEncryptedAuthenticationHeaderTenants:
                              type: object
                              nullable: true
                            connected:
                              type: boolean
                            modules:
                              type: object
                              nullable: true
                      total:
                        type: integer
                      pkgTypes:
                        type: array
                        items:
                          type: string
                      requestedLogs:
                        type: object
                        properties: {}
                      engineGroups:
                        type: array
                        items:
                          type: object
                          properties: {}
                  health:
                    type: object
                    properties:
                      id:
                        type: string
                      version:
                        type: integer
                      cacheVersn:
                        type: integer
                      sequenceNumber:
                        type: integer
                      primaryTerm:
                        type: integer
                      modified:
                        type: string
                      sizeInBytes:
                        type: integer
                      sortValues:
                        type: array
                        items:
                          type: string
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
                  rocket_test_xsoar_long_running_integration_fetch_incidents_NbrfwigR:
                    type: object
                    properties:
                      id:
                        type: string
                      version:
                        type: integer
                      cacheVersn:
                        type: integer
                      sequenceNumber:
                        type: integer
                      primaryTerm:
                        type: integer
                      modified:
                        type: string
                      sizeInBytes:
                        type: integer
                      sortValues:
                        type: array
                        items:
                          type: string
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
                  instances:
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
                        sequenceNumber:
                          type: integer
                        primaryTerm:
                          type: integer
                        modified:
                          type: string
                        sizeInBytes:
                          type: integer
                        sortValues:
                          type: array
                          items:
                            type: string
                        packID:
                          type: string
                        packName:
                          type: string
                        itemVersion:
                          type: string
                        fromServerVersion:
                          type: string
                        toServerVersion:
                          type: string
                        propagationLabels:
                          type: array
                          items:
                            type: string
                        definitionId:
                          type: string
                        prevName:
                          type: string
                        password:
                          type: string
                        enabled:
                          type: string
                        name:
                          type: string
                        configvalues:
                          type: object
                          properties:
                            create_relationships:
                              type: boolean
                            feed:
                              type: boolean
                            feedBypassExclusionList:
                              type: boolean
                            feedFetchInterval:
                              type: string
                            feedIncremental:
                              type: boolean
                            feedReliability:
                              type: string
                            url:
                              type: string
                        configtypes:
                          type: object
                          properties:
                            create_relationships:
                              type: integer
                            feed:
                              type: integer
                            feedBypassExclusionList:
                              type: integer
                            feedFetchInterval:
                              type: integer
                            feedIncremental:
                              type: integer
                            feedReliability:
                              type: integer
                            url:
                              type: integer
                        brand:
                          type: string
                        category:
                          type: string
                        path:
                          type: string
                        executable:
                          type: string
                        cmdline:
                          type: string
                        engine:
                          type: string
                        engineGroup:
                          type: string
                        hidden:
                          type: boolean
                        isIntegrationScript:
                          type: boolean
                        islongRunning:
                          type: boolean
                        mappingId:
                          type: string
                        outgoingMapperId:
                          type: string
                        incomingMapperId:
                          type: string
                        remoteSync:
                          type: boolean
                        isSystemIntegration:
                          type: boolean
                        canSample:
                          type: boolean
                        defaultIgnore:
                          type: boolean
                        integrationLogLevel:
                          type: string
                        commandsPermissions:
                          type: object
                          nullable: true
                        longRunningId:
                          type: string
                        incidentFetchInterval:
                          type: integer
                        eventFetchInterval:
                          type: integer
                        assetsFetchInterval:
                          type: integer
                        servicesID:
                          type: string
                        isBuiltin:
                          type: boolean
                        hybrid:
                          type: boolean
                        configuration:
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
                            packID:
                              type: string
                            packName:
                              type: string
                            itemVersion:
                              type: string
                            fromServerVersion:
                              type: string
                            toServerVersion:
                              type: string
                            definitionId:
                              type: string
                            vcShouldIgnore:
                              type: boolean
                            vcShouldKeepItemLegacyProdMachine:
                              type: boolean
                            commitMessage:
                              type: string
                            shouldCommit:
                              type: boolean
                            name:
                              type: string
                            prevName:
                              type: string
                            display:
                              type: string
                            brand:
                              type: string
                            category:
                              type: string
                            icon:
                              type: string
                            description:
                              type: string
                            configuration:
                              type: object
                              nullable: true
                            integrationScript:
                              type: object
                              nullable: true
                            hidden:
                              type: boolean
                            canGetSamples:
                              type: boolean
                        data:
                          type: array
                          items:
                            type: object
                            properties:
                              display:
                                type: string
                              displayPassword:
                                type: string
                              name:
                                type: string
                              defaultValue:
                                type: string
                              type:
                                type: integer
                              required:
                                type: boolean
                              hidden:
                                type: boolean
                              hiddenUsername:
                                type: boolean
                              hiddenPassword:
                                type: boolean
                              options:
                                type: object
                                nullable: true
                              info:
                                type: string
                              hasvalue:
                                type: boolean
                              value:
                                type: boolean
                        displayPassword:
                          type: string
                        passwordProtected:
                          type: boolean
                        mappable:
                          type: boolean
                        remoteSyncableIn:
                          type: boolean
                        remoteSyncableOut:
                          type: boolean
                        isFetchSamples:
                          type: boolean
                        debugMode:
                          type: boolean
      operationId: post-settings-integration-search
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
      requestBody:
        content:
          application/json:
            schema:
              type: object
        description: Request payload.
      description: "Get details on all of the integrations, integration instances, engines, and health.\r\n\r\nThe response is likely to be very large."
```
