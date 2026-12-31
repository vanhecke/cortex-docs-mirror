# Integrations
Applies to: XSIAM
src: xsiam-api/integrations/integrations

APIs for managing integration instances and credentials.

## Get all integrations

> Get all integrations.

Server: `https://api-yourfqdn`

Tag `Integrations`

**GET** `/xsoar/public/v1/settings/integration-commands` (get-xsoar-settings-integration-commands)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Responses:
- 200: OK
  - `category` (string)
  - `commands` (array of object)
    - `arguments` (array of object)
      - `default` (boolean)
      - `defaultValue` (string)
      - `deprecated` (boolean)
      - `description` (string)
      - `hidden` (boolean)
      - `name` (string)
      - `required` (boolean)
      - `secret` (boolean)
      - `type` (string)
    - `cartesian` (boolean)
    - `definitionId` (string)
    - `deprecated` (boolean)
    - `description` (string)
    - `docsHidden` (boolean)
    - `execution` (boolean)
    - `gomAction` (boolean)
    - `hidden` (boolean)
    - `important` (object)
    - `indicatorAction` (boolean)
    - `name` (string)
    - `outputs` (object)
    - `permitted` (boolean)
    - `polling` (boolean)
    - `sensitive` (boolean)
    - `timeout` (integer)
  - `description` (string)
  - `detailedDescription` (string)
  - `display` (string)
  - `feed` (boolean)
  - `id` (string)
  - `name` (string)

## Delete an integration instance by its ID

> Delete an integration instance identified by its ID.

Server: `https://api-yourfqdn`

Tag `Integrations`

**DELETE** `/xsoar/public/v1/settings/integration/{instance_id}` (delete-settings-integration-id)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Responses:
- 200: OK

## Get details on integration instances, engines, and health

> Get details on all of the integrations, integration instances, engines, and health.> \
>> \
> The response is likely to be very large.

Server: `https://api-yourfqdn`

Tag `Integrations`

**POST** `/xsoar/public/v1/settings/integration/search` (post-settings-integration-search)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Request body (application/json): Request payload.:
- (object)
Responses:
- 200: OK
  - `configurations` (array of object)
    - `brand` (string)
    - `cacheVersn` (integer)
    - `canGetSamples` (boolean)
    - `category` (string)
    - `commitMessage` (string)
    - `configuration` (array of object)
      - `defaultValue` (string)
      - `display` (string)
      - `displayPassword` (string)
      - `hidden` (boolean)
      - `hiddenPassword` (boolean)
      - `hiddenUsername` (boolean)
      - `info` (string)
      - `name` (string)
      - `options` (array of string)
      - `required` (boolean)
      - `type` (integer)
    - `definitionId` (string)
    - `description` (string)
    - `detailedDescription` (string)
    - `display` (string)
    - `fromServerVersion` (string)
    - `hidden` (boolean)
    - `icon` (string)
    - `id` (string)
    - `image` (string)
    - `integrationScript` (object)
      - `commands` (array of object)
        - `arguments` (array of object)
          - `default` (boolean)
          - `defaultValue` (string)
          - `deprecated` (boolean)
          - `description` (string)
          - `hidden` (boolean)
          - `name` (string)
          - `required` (boolean)
          - `secret` (boolean)
          - `type` (string)
        - `cartesian` (boolean)
        - `definitionId` (string)
        - `deprecated` (boolean)
        - `description` (string)
        - `docsHidden` (boolean)
        - `execution` (boolean)
        - `gomAction` (boolean)
        - `hidden` (boolean)
        - `important` (object)
        - `indicatorAction` (boolean)
        - `name` (string)
        - `outputs` (object)
        - `permitted` (boolean)
        - `polling` (boolean)
        - `sensitive` (boolean)
        - `timeout` (integer)
      - `dockerImage` (string)
      - `feed` (boolean)
      - `isFetch` (boolean)
      - `isFetchAssets` (boolean)
      - `isFetchCredentials` (boolean)
      - `isFetchEvents` (boolean)
      - `isFetchSamples` (boolean)
      - `isMappable` (boolean)
      - `isRemoteSyncIn` (boolean)
      - `isRemoteSyncOut` (boolean)
      - `longRunning` (boolean)
      - `longRunningPortMapping` (boolean)
      - `nativeImage` (array of string)
      - `resetContext` (boolean)
      - `runOnce` (boolean)
      - `script` (string)
      - `subtype` (string)
      - `type` (string)
    - `itemVersion` (string)
    - `modified` (string)
    - `name` (string)
    - `packID` (string)
    - `packName` (string)
    - `packPropagationLabels` (array of string)
    - `prevName` (string)
    - `primaryTerm` (integer)
    - `propagationLabels` (array of object)
    - `sequenceNumber` (integer)
    - `shouldCommit` (boolean)
    - `sizeInBytes` (integer)
    - `sortValues` (array of string)
    - `system` (boolean)
    - `toServerVersion` (string)
    - `vcShouldIgnore` (boolean)
    - `vcShouldKeepItemLegacyProdMachine` (boolean)
    - `version` (integer)
  - `engines` (object)
    - `engineGroups` (array of object)
    - `engines` (array of object)
      - `allowOnTenant` (boolean)
      - `baseUrl` (string)
      - `buildVersion` (string)
      - `cacheVersn` (integer)
      - `config` (string)
      - `connected` (boolean)
      - `definitionId` (string)
      - `demistoVersion` (string)
      - `engineGroup` (string)
      - `firstSeen` (string)
      - `fromServerVersion` (string)
      - `host` (string)
      - `id` (string)
      - `isDefault` (boolean)
      - `isLegacy` (boolean)
      - `itemVersion` (string)
      - `lastConnectedApp` (string)
      - `lastDisconnect` (string)
      - `lastSeen` (string)
      - `locked` (boolean)
      - `md5` (string)
      - `modified` (string)
      - `modules` (object)
      - `name` (string)
      - `os` (string)
      - `packID` (string)
      - `packName` (string)
      - `packageFileHash` (string)
      - `pkgName` (string)
      - `pkgType` (string)
      - `prevName` (string)
      - `primaryTerm` (integer)
      - `protocolVersion` (string)
      - `pyramidAPIEncryptedAuthenticationHeader` (string)
      - `pyramidAPIEncryptedAuthenticationHeaderTenants` (object)
      - `sequenceNumber` (integer)
      - `serviceName` (string)
      - `sizeInBytes` (integer)
      - `sortValues` (array of string)
      - `tenantNames` (object)
      - `toServerVersion` (string)
      - `underUpgrade` (boolean)
      - `user` (string)
      - `version` (integer)
      - `workers` (integer)
    - `pkgTypes` (array of string)
    - `requestedLogs` (object)
    - `total` (integer)
  - `health` (object)
    - `assetsPulled` (integer)
    - `brand` (string)
    - `cacheVersn` (integer)
    - `creation_time` (string)
    - `eventsPulled` (integer)
    - `fetchDuration` (integer)
    - `id` (string)
    - `incidentsDropped` (integer)
    - `incidentsPulled` (integer)
    - `indicatorsPulled` (integer)
    - `instance` (string)
    - `lastError` (string)
    - `lastIngestionDuration` (integer)
    - `lastPullTime` (string)
    - `modified` (string)
    - `primaryTerm` (integer)
    - `sequenceNumber` (integer)
    - `sizeInBytes` (integer)
    - `sortValues` (array of string)
    - `sum_day` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 24 hours.
    - `sum_hour` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last hour.
    - `sum_week` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 7 days.
    - `type` (integer)
    - `version` (integer)
  - `instances` (array of object)
    - `assetsFetchInterval` (integer)
    - `brand` (string)
    - `cacheVersn` (integer)
    - `canSample` (boolean)
    - `category` (string)
    - `cmdline` (string)
    - `commandsPermissions` (object)
    - `configtypes` (object)
      - `create_relationships` (integer)
      - `feed` (integer)
      - `feedBypassExclusionList` (integer)
      - `feedFetchInterval` (integer)
      - `feedIncremental` (integer)
      - `feedReliability` (integer)
      - `url` (integer)
    - `configuration` (object)
      - `brand` (string)
      - `cacheVersn` (integer)
      - `canGetSamples` (boolean)
      - `category` (string)
      - `commitMessage` (string)
      - `configuration` (object)
      - `definitionId` (string)
      - `description` (string)
      - `display` (string)
      - `fromServerVersion` (string)
      - `hidden` (boolean)
      - `icon` (string)
      - `id` (string)
      - `integrationScript` (object)
      - `itemVersion` (string)
      - `modified` (string)
      - `name` (string)
      - `packID` (string)
      - `packName` (string)
      - `prevName` (string)
      - `shouldCommit` (boolean)
      - `sizeInBytes` (integer)
      - `toServerVersion` (string)
      - `vcShouldIgnore` (boolean)
      - `vcShouldKeepItemLegacyProdMachine` (boolean)
      - `version` (integer)
    - `configvalues` (object)
      - `create_relationships` (boolean)
      - `feed` (boolean)
      - `feedBypassExclusionList` (boolean)
      - `feedFetchInterval` (string)
      - `feedIncremental` (boolean)
      - `feedReliability` (string)
      - `url` (string)
    - `data` (array of object)
      - `defaultValue` (string)
      - `display` (string)
      - `displayPassword` (string)
      - `hasvalue` (boolean)
      - `hidden` (boolean)
      - `hiddenPassword` (boolean)
      - `hiddenUsername` (boolean)
      - `info` (string)
      - `name` (string)
      - `options` (object)
      - `required` (boolean)
      - `type` (integer)
      - `value` (boolean)
    - `debugMode` (boolean)
    - `defaultIgnore` (boolean)
    - `definitionId` (string)
    - `displayPassword` (string)
    - `enabled` (string)
    - `engine` (string)
    - `engineGroup` (string)
    - `eventFetchInterval` (integer)
    - `executable` (string)
    - `fromServerVersion` (string)
    - `hidden` (boolean)
    - `hybrid` (boolean)
    - `id` (string)
    - `incidentFetchInterval` (integer)
    - `incomingMapperId` (string)
    - `integrationLogLevel` (string)
    - `isBuiltin` (boolean)
    - `isFetchSamples` (boolean)
    - `isIntegrationScript` (boolean)
    - `isSystemIntegration` (boolean)
    - `islongRunning` (boolean)
    - `itemVersion` (string)
    - `longRunningId` (string)
    - `mappable` (boolean)
    - `mappingId` (string)
    - `modified` (string)
    - `name` (string)
    - `outgoingMapperId` (string)
    - `packID` (string)
    - `packName` (string)
    - `password` (string)
    - `passwordProtected` (boolean)
    - `path` (string)
    - `prevName` (string)
    - `primaryTerm` (integer)
    - `propagationLabels` (array of string)
    - `remoteSync` (boolean)
    - `remoteSyncableIn` (boolean)
    - `remoteSyncableOut` (boolean)
    - `sequenceNumber` (integer)
    - `servicesID` (string)
    - `sizeInBytes` (integer)
    - `sortValues` (array of string)
    - `toServerVersion` (string)
    - `version` (integer)
  - `rocket_test_xsoar_long_running_integration_fetch_incidents_NbrfwigR` (object)
    - `assetsPulled` (integer)
    - `brand` (string)
    - `cacheVersn` (integer)
    - `creation_time` (string)
    - `eventsPulled` (integer)
    - `fetchDuration` (integer)
    - `id` (string)
    - `incidentsDropped` (integer)
    - `incidentsPulled` (integer)
    - `indicatorsPulled` (integer)
    - `instance` (string)
    - `lastError` (string)
    - `lastIngestionDuration` (integer)
    - `lastPullTime` (string)
    - `modified` (string)
    - `primaryTerm` (integer)
    - `sequenceNumber` (integer)
    - `sizeInBytes` (integer)
    - `sortValues` (array of string)
    - `sum_day` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 24 hours.
    - `sum_hour` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last hour.
    - `sum_week` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 7 days.
    - `type` (integer)
    - `version` (integer)

## Fetch a integration instance's execution history

> For integrations that fetch incidents or indicators in predefined intervals, fetch the execution history for the specified integration instance.\
> \
> \*\*Note:\*\* The \`lastRun\` field in each history entry is a serialized JSON string representing internal integration state. This field has a size limitation and may be truncated for integrations with large state objects. When truncated, the value may not be valid JSON. Do not rely on parsing \`lastRun\` for production monitoring workflows.

Server: `https://api-yourfqdn`

Tag `Integrations`

**POST** `/xsoar/public/v1/settings/integration/fetch-history` (post-xsoar-public-v1-settings-integration-fetch-history)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Request body (application/json): Request payload.:
- `brand` (string): Integration name
- `instance` (string): Instance name
Responses:
- 200: OK
  - `brand` (string)
  - `data` (array of object)
    - `assetsPulled` (integer)
    - `brand` (string)
    - `cacheVersn` (integer)
    - `creation_time` (string)
    - `eventsPulled` (integer)
    - `fetchDuration` (integer)
    - `id` (string)
    - `incidentsDropped` (integer)
    - `incidentsPulled` (integer)
    - `indicatorsPulled` (integer)
    - `instance` (string)
    - `lastError` (string)
    - `lastIngestionDuration` (integer)
    - `lastPullTime` (string)
    - `lastRun` (string): A serialized JSON string containing the integration instance's internal fetch state. This field has a size limitation and may be truncated, resulting in invalid JSON.
    - `modified` (string)
    - `sizeInBytes` (integer)
    - `status` (string)
    - `sum_day` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 24 hours.
    - `sum_hour` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last hour.
    - `sum_week` (integer): Combined total of incidents, events, indicators, assets, and credentials pulled by this integration instance during the last 7 days.
    - `type` (integer)
    - `version` (integer)
  - `instance` (string)
  - `total` (integer)

## Create an instance of an integration

> Create a new instance of an integration.

Server: `https://api-yourfqdn`

Tag `Integrations`

**PUT** `/xsoar/public/v1/settings/integration` (put-xsoar-public-v1-settings-integration)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Request body (application/json): Request payload.:
- `brand` (string)
- `canSample` (boolean)
- `category` (string)
- `configuration` (object)
  - `brand` (string)
  - `cacheVersn` (integer)
  - `canGetSamples` (boolean)
  - `category` (string)
  - `commitMessage` (string)
  - `configuration` ()
  - `definitionId` (string)
  - `description` (string)
  - `detailedDescription` (string)
  - `display` (string)
  - `fromServerVersion` (string)
  - `hidden` (boolean)
  - `icon` (string)
  - `id` (string)
  - `instances` (array of object)
  - `integrationScript` (object)
    - `commands` (array of object)
    - `dockerImage` (string)
    - `feed` (boolean)
    - `isFetch` (boolean)
    - `isFetchAssets` (boolean)
    - `isFetchCredentials` (boolean)
    - `isFetchEvents` (boolean)
    - `isFetchSamples` (boolean)
    - `isMappable` (boolean)
    - `isRemoteSyncIn` (boolean)
    - `isRemoteSyncOut` (boolean)
    - `longRunning` (boolean)
    - `longRunningPortMapping` (boolean)
    - `resetContext` (boolean)
    - `runOnce` (boolean)
    - `script` (string)
    - `subtype` (string)
    - `type` (string)
  - `itemVersion` (string)
  - `modified` (string)
  - `name` (string)
  - `packID` (string)
  - `packName` (string)
  - `prevName` (string)
  - `primaryTerm` (integer)
  - `propagationLabels` (array of object)
  - `sequenceNumber` (integer)
  - `shouldCommit` (boolean)
  - `sizeInBytes` (integer)
  - `toServerVersion` (string)
  - `vcShouldIgnore` (boolean)
  - `vcShouldKeepItemLegacyProdMachine` (boolean)
  - `version` (integer)
- `data` (array of object)
  - `defaultValue` (string)
  - `display` (string)
  - `displayPassword` (string)
  - `hasvalue` (boolean)
  - `hidden` (boolean)
  - `hiddenPassword` (boolean)
  - `hiddenUsername` (boolean)
  - `info` (string)
  - `name` (string)
  - `options` (string)
  - `required` (integer)
  - `type` (string)
  - `value` (string)
- `defaultIgnore` (boolean)
- `enabled` (string)
- `engine` (string)
- `engineGroup` (string)
- `id` (string)
- `incomingMapperId` (string)
- `integrationLogLevel` (string)
- `isIntegrationScript` (boolean)
- `isLongRunning` (boolean)
- `mappingId` (string)
- `name` (string): Instance name
- `outgoingMapperId` (string)
- `passwordProtected` (boolean)
- `propagationLabels` (array of string)
- `resetContext` (boolean)
- `version` (integer)
Responses:
- 200: OK
  - `assetsFetchInterval` (integer)
  - `brand` (string)
  - `cacheVersn` (integer)
  - `canSample` (boolean)
  - `category` (string)
  - `cmdline` (string)
  - `commandsPermissions` (object)
  - `configtypes` (object)
  - `configuration` (object)
    - `brand` (string)
    - `cacheVersn` (integer)
    - `canGetSamples` (boolean)
    - `category` (string)
    - `commitMessage` (string)
    - `configuration` (object)
    - `definitionId` (string)
    - `description` (string)
    - `detailedDescription` (string)
    - `display` (string)
    - `fromServerVersion` (string)
    - `hidden` (boolean)
    - `icon` (string)
    - `id` (string)
    - `integrationScript` (object)
      - `commands` (array of object)
      - `dockerImage` (string)
      - `feed` (boolean)
      - `isFetch` (boolean)
      - `isFetchAssets` (boolean)
      - `isFetchCredentials` (boolean)
      - `isFetchEvents` (boolean)
      - `isFetchSamples` (boolean)
      - `isMappable` (boolean)
      - `isRemoteSyncIn` (boolean)
      - `isRemoteSyncOut` (boolean)
      - `longRunning` (boolean)
      - `longRunningPortMapping` (boolean)
      - `resetContext` (boolean)
      - `runOnce` (boolean)
      - `subtype` (string)
      - `type` (string)
    - `itemVersion` (string)
    - `modified` (string)
    - `name` (string)
    - `packID` (string)
    - `packName` (string)
    - `prevName` (string)
    - `primaryTerm` (integer)
    - `propagationLabels` (array of object)
    - `sequenceNumber` (integer)
    - `shouldCommit` (boolean)
    - `sizeInBytes` (integer)
    - `toServerVersion` (string)
    - `vcShouldIgnore` (boolean)
    - `vcShouldKeepItemLegacyProdMachine` (boolean)
    - `version` (integer)
  - `configvalues` (object)
  - `data` (object)
  - `debugMode` (boolean)
  - `defaultIgnore` (boolean)
  - `definitionId` (string)
  - `displayPassword` (string)
  - `enabled` (string)
  - `engine` (string)
  - `engineGroup` (string)
  - `eventFetchInterval` (integer)
  - `executable` (string)
  - `fromServerVersion` (string)
  - `hidden` (boolean)
  - `hybrid` (boolean)
  - `id` (string)
  - `incidentFetchInterval` (integer)
  - `incomingMapperId` (string)
  - `integrationLogLevel` (string)
  - `isBuiltin` (boolean)
  - `isFetchSamples` (boolean)
  - `isIntegrationScript` (boolean)
  - `isSystemIntegration` (boolean)
  - `islongRunning` (boolean)
  - `itemVersion` (string)
  - `longRunningId` (string)
  - `mappable` (boolean)
  - `mappingId` (string)
  - `modified` (string)
  - `name` (string)
  - `outgoingMapperId` (string)
  - `packID` (string)
  - `packName` (string)
  - `passwordProtected` (boolean)
  - `path` (string)
  - `prevName` (string)
  - `primaryTerm` (integer)
  - `propagationLabels` (array of string)
  - `remoteSync` (boolean)
  - `remoteSyncableIn` (boolean)
  - `remoteSyncableOut` (boolean)
  - `sequenceNumber` (integer)
  - `servicesID` (string)
  - `sizeInBytes` (integer)
  - `toServerVersion` (string)
  - `version` (integer)

## Reset integration instance last run timestamp

> Reset the last run timestamp on the specified integration instance.

Server: `https://api-yourfqdn`

Tag `Integrations`

**POST** `/xsoar/public/v1/settings/integration/reset/{instance_id}` (post-xsoar-public-v1-settings-integration-reset-instance_id)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Request body (application/json): Request payload.:
Responses:
- 200: OK

## Delete credentials

> Delete the integration instance credentials specified by ID.\
> \
> For more information on integration instance credentials, see \[Manage credentials]\(https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/manage-credentials).

Server: `https://api-yourfqdn`

Tag `Integrations`

**POST** `/xsoar/public/v1/settings/credentials/delete` (post-xsoar-public-v1-settings-credentials-delete)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Request body (application/json): Request payload.:
- `id` (string)
Responses:
- 200: OK

## Get all credentials

> Get all integration instance credentials and their details.\
> \
> For more information on integration instance credentials, see \[Manage credentials]\(https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/manage-credentials).

Server: `https://api-yourfqdn`

Tag `Integrations`

**POST** `/xsoar/public/v1/settings/credentials` (post-xsoar-public-v1-settings-credentials)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Request body (application/json): Request payload.:
- `page` (integer)
- `query` (string)
- `size` (integer)
Responses:
- 200: OK
  - `credentials` (array of object)
    - `cacheVersn` (integer)
    - `hasCertificate` (boolean)
    - `hasCertificatePass` (boolean)
    - `hasPassword` (boolean)
    - `id` (string)
    - `locked` (boolean)
    - `modified` (string)
    - `name` (string)
    - `primaryTerm` (integer)
    - `sequenceNumber` (integer)
    - `sizeInBytes` (integer)
    - `user` (string)
    - `vaultInstanceId` (string)
    - `version` (integer)
    - `workgroup` (string)
  - `total` (integer): Total number of credentials returned.

## Create or update credentials

> Create integration instance credentials or update existing credentials.\
> \
> \*\*Create credentials\*\*\
> \
> Omit \`id\` (or set it to an empty string or null) and set \`version\` to \`0\`. The credential ID is set to the value of \`name\`.\
> \
> \*\*Update credentials\*\*\
> \
> Send the credential object returned by the Get all credentials endpoint or by a previous create or update request, with your changes applied. Include \`id\`, \`version\`, \`primaryTerm\`, and \`sequenceNumber\`:\
> \- The update succeeds only if \`primaryTerm\` and \`sequenceNumber\` match the stored credential. If the credential was changed since you retrieved it, the request fails with an \`errOptimisticLock\` error. Retrieve the credential again and resend the request.\
> \- If you omit \`primaryTerm\` and \`sequenceNumber\`, or set \`version\` to \`-1\`, the stored credential is overwritten without a concurrency check.\
> \- Secret values (\`password\`, \`sshkey\`, and \`sshkeyPass\`) are never returned in responses. To replace a secret, send the new value and set the matching flag (\`hasPassword\`, \`hasCertificate\`, or \`hasCertificatePass\`) to \`true\`. If the flag is \`false\` or omitted, the stored secret is kept and the value in the request is ignored.\
> \
> Field names are case-sensitive camelCase. Fields that aren't recognized, such as snake\_case variants, are ignored.\
> \
> For more information on integration instance credentials, see \[Manage credentials]\(https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/manage-credentials).

Server: `https://api-yourfqdn`

Tag `Integrations`

**PUT** `/xsoar/public/v1/settings/credentials` (put-xsoar-public-v1-settings-credentials)
Headers: `Authorization` (string, required): api_key; `x-xdr-auth-id` (string, required): api_key_id
Request body (application/json, required): Credential details. To create credentials, omit `id` and set `version` to `0`. To update credentials, send the existing credential object with your changes, including `id`, `version`, `primaryTerm`, and `sequenceNumber`.:
- `hasCertificate` (boolean, default `false`): When updating credentials, set to `true` to replace the stored SSH key or certificate with the value of `sshkey`. If `false`, the stored value is kept.
- `hasCertificatePass` (boolean, default `false`): When updating credentials, set to `true` to replace the stored passphrase with the value of `sshkeyPass`. If `false`, the stored value is kept.
- `hasPassword` (boolean, default `false`): When updating credentials, set to `true` to replace the stored password with the value of `password`. If `false`, the stored password is kept.
- `id` (string): Credential ID. Omit or leave empty when creating credentials. The ID is set to the value of `name`. Required when updating credentials.
- `locked` (boolean): Read-only. Indicates whether the credentials were propagated from the main account in a multi-tenant deployment. The value in the request is ignored and the stored value is kept.
- `name` (string, required): Unique credential name. Can't contain parentheses. When creating credentials, this value is also used as the credential ID.
- `password` (string): Password. Stored encrypted and never returned in responses. When updating credentials, this value is applied only if `hasPassword` is `true`.
- `primaryTerm` (integer int64): Primary term of the stored credential revision. Used together with `sequenceNumber` to detect whether the credentials were changed since you retrieved them. When updating credentials, send the `primaryTerm` value returned for the credential. Omit when creating credentials.
- `sequenceNumber` (integer int64): Sequence number of the stored credential revision. Increases each time the credentials are saved. Used together with `primaryTerm` to detect whether the credentials were changed since you retrieved them. When updating credentials, send the `sequenceNumber` value returned for the credential. Omit when creating credentials.
- `sshkey` (string): SSH private key or certificate. Stored encrypted and never returned in responses. When updating credentials, this value is applied only if `hasCertificate` is `true`.
- `sshkeyPass` (string): Passphrase for the SSH key or certificate. Stored encrypted and never returned in responses. When updating credentials, this value is applied only if `hasCertificatePass` is `true`.
- `user` (string): Username.
- `vaultInstanceId` (string): ID of the external credentials vault integration instance that the credentials are fetched from. Leave empty for credentials stored in Cortex XSIAM.
- `version` (integer int64): Set to `0` when creating credentials. When updating credentials, send the value returned for the credential. Set to `-1` to overwrite the stored credential without a concurrency check.
- `workgroup` (string): Workgroup or domain.
Responses:
- 200: The created or updated credentials. Secret values (`password`, `sshkey`, and `sshkeyPass`) aren't returned.
  - `cacheVersn` (integer): Internal cache version.
  - `hasCertificate` (boolean): Whether an SSH key or certificate is stored.
  - `hasCertificatePass` (boolean): Whether an SSH key passphrase is stored.
  - `hasPassword` (boolean): Whether a password is stored.
  - `id` (string): Credential ID.
  - `locked` (boolean): Whether the credentials were propagated from the main account in a multi-tenant deployment and can be changed only from the main account.
  - `modified` (string date-time): Time the credentials were last modified, in ISO 8601 format.
  - `name` (string): Credential name.
  - `primaryTerm` (integer int64): Primary term of the stored credential revision. Used together with `sequenceNumber` for concurrency control. Include this value when you update the credentials. Omit when creating credentials.
  - `sequenceNumber` (integer int64): Sequence number of the stored credential revision. Increases each time the credentials are saved. Used together with `primaryTerm` for concurrency control. Include this value when you update the credentials. Omit when creating credentials.
  - `sizeInBytes` (integer): Size of the stored credential object, in bytes.
  - `user` (string): Username.
  - `vaultInstanceId` (string): ID of the external credentials vault integration instance. Empty for credentials stored in Cortex XSIAM.
  - `version` (integer int64): Credential version. Incremented by 1 each time the credentials are updated.
  - `workgroup` (string): Workgroup or domain.
- 400: Bad request. Returned when the request body isn't valid JSON, the credential name already exists or contains parentheses, the credentials were changed since you retrieved them (`errOptimisticLock`), or the credentials couldn't be saved.
  - `detail` (string): Error description.
  - `encrypted` (boolean)
  - `error` (string): Underlying error message.
  - `id` (string): Error ID.
  - `multires` (object): Per-tenant results when the request is propagated to child tenants in a multi-tenant deployment.
  - `status` (integer): HTTP status code.
  - `title` (string): Error title.
- 403: Forbidden. Returned when the API key is missing, invalid, or doesn't have permission to edit credentials, or when a child tenant tries to change locked credentials that were propagated from the main account.
  - `detail` (string): Error description.
  - `encrypted` (boolean)
  - `error` (string): Underlying error message.
  - `id` (string): Error ID.
  - `multires` (object): Per-tenant results when the request is propagated to child tenants in a multi-tenant deployment.
  - `status` (integer): HTTP status code.
  - `title` (string): Error title.
