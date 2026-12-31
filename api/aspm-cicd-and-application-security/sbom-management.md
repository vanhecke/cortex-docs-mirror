# SBOM Management
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/sbom-management, xdr-api/aspm-cicd-and-application-security/sbom-management, cortex-cloud-api/aspm-cicd-and-application-security/sbom-management

APIs for managing SBOMs

## Get an SBOM for the specified repository

[only XSIAM]

> Get an SBOM (Software Bill of Materials) report for the specified repository.\
> \
> Only the following combinations are supported:\
> \
> \`format\`: \`cyclonedx\`\
> \`fileType\`: \`json\` or \`xml\`\
> \`version: \`1.4\` or \`1.5\` or \`1.6\`\
> \
> \`format\`: \`spdx\`\
> \`fileType\`: \`json\` or \`txt\`\
> \`version: \`2.3\`\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get an SBOM (Software Bill of Materials) report for the specified repository.\
> \
> Only the following combinations are supported:\
> \
> \`format\`: \`cyclonedx\`\
> \`fileType\`: \`json\` or \`xml\`\
> \`version: \`1.4\` or \`1.5\` or \`1.6\`\
> \
> \`format\`: \`spdx\`\
> \`fileType\`: \`json\` or \`txt\`\
> \`version: \`2.3\`\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get an SBOM (Software Bill of Materials) report for the specified repository.\
> \
> Only the following combinations are supported:\
> \
> \`format\`: \`cyclonedx\`\
> \`fileType\`: \`json\` or \`xml\`\
> \`version: \`1.4\` or \`1.5\` or \`1.6\`\
> \
> \`format\`: \`spdx\`\
> \`fileType\`: \`json\` or \`txt\`\
> \`version: \`2.3\`\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `SBOM management`

**GET** `/public_api/appsec/v1/sbom/repository` (GetSBOMReport)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `repoId` (string, required): Unique identifier of the repository for which to retrieve the SBOM report. To retrieve this value, call `GET /public_api/appsec/v1/repositories` and use the `id` field from each repository object in the response.; `branchName` (string): Branch name for which you want to export the SBOM.; `fileType` (string, default `xml`, enum: json, xml, txt): Define the file type you want to export. For cyclonedx, either json or xml. For spdx, either json or txt.; `version` (string, default `1.6`, enum: 1.4, 1.5, 1.6, 2.3): For cyclonedx, version can be 1.4, 1.5, or 1.6. For spdx, version is 2.3.; `format` (string, default `cyclonedx`, enum: cyclonedx, spdx): Define the SBOM format.
Responses:
- 200: Ok. The SBOM report was generated successfully. The response body is the raw SBOM file content streamed directly (not base64-encoded).
  - (string byte): Raw CycloneDX or SPDX XML or JSON file content, streamed directly in the response body.

## Get all SBOMs for the specified organization

[only XSIAM]

> Returns SBOM reports for \*\*all repositories\*\* belonging to the specified organization, bundled as a single downloadable ZIP file.\
> \
> \
> \*\*Downloading the ZIP file\*\*\
> \
> A successful \`200\` response returns the SBOMs as a \`.zip\` archive. How you save the file depends on your HTTP client.\
> \
> \*\*Using cURL\*\*\
> \
> Add the \`-o\` flag to save the response body directly to a local file:\
> \
> \`\`\`bash\
> curl --location 'https://api-\<yourfqdn>/public\_api/appsec/v1/sbom/organization?orgName=\<orgName>\&fileType=xml\&version=1.6\&format=cyclonedx' \\\
>   \--header 'Authorization: \<api\_key>' \\\
>   \--header 'x-xdr-auth-id: \<api\_key\_id>' \\\
>   -o ./sbom-org-export.zip\
> \`\`\`\
> \
> This saves the ZIP archive as \`sbom-org-export.zip\` in the current directory.\
> \
> \*\*Using Postman\*\*\
> \
> After sending the request, click \*\*Send > Download Response\*\* to save the \`.zip\` file to your local system.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.\
>

[/only]

[only XDR]

> Returns SBOM reports for \*\*all repositories\*\* belonging to the specified organization, bundled as a single downloadable ZIP file.\
> \
> \
> \*\*Downloading the ZIP file\*\*\
> \
> A successful \`200\` response returns the SBOMs as a \`.zip\` archive. How you save the file depends on your HTTP client.\
> \
> \*\*Using cURL\*\*\
> \
> Add the \`-o\` flag to save the response body directly to a local file:\
> \
> \`\`\`bash\
> curl --location 'https://api-\<yourfqdn>/public\_api/appsec/v1/sbom/organization?orgName=\<orgName>\&fileType=xml\&version=1.6\&format=cyclonedx' \\\
>   \--header 'Authorization: \<api\_key>' \\\
>   \--header 'x-xdr-auth-id: \<api\_key\_id>' \\\
>   -o ./sbom-org-export.zip\
> \`\`\`\
> \
> This saves the ZIP archive as \`sbom-org-export.zip\` in the current directory.\
> \
> \*\*Using Postman\*\*\
> \
> After sending the request, click \*\*Send > Download Response\*\* to save the \`.zip\` file to your local system.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.\
>

[/only]

[only CLOUD]

> Returns SBOM reports for \*\*all repositories\*\* belonging to the specified organization, bundled as a single downloadable ZIP file.\
> \
> \
> \*\*Downloading the ZIP file\*\*\
> \
> A successful \`200\` response returns the SBOMs as a \`.zip\` archive. How you save the file depends on your HTTP client.\
> \
> \*\*Using cURL\*\*\
> \
> Add the \`-o\` flag to save the response body directly to a local file:\
> \
> \`\`\`bash\
> curl --location 'https://api-\<yourfqdn>/public\_api/appsec/v1/sbom/organization?orgName=\<orgName>\&fileType=xml\&version=1.6\&format=cyclonedx' \\\
>   \--header 'Authorization: \<api\_key>' \\\
>   \--header 'x-xdr-auth-id: \<api\_key\_id>' \\\
>   -o ./sbom-org-export.zip\
> \`\`\`\
> \
> This saves the ZIP archive as \`sbom-org-export.zip\` in the current directory.\
> \
> \*\*Using Postman\*\*\
> \
> After sending the request, click \*\*Send > Download Response\*\* to save the \`.zip\` file to your local system.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.\
>

[/only]

Server: `https://api-yourfqdn`

Tag `SBOM management`

[only XSIAM]

**GET** `/public_api/appsec/v1/sbom/organization` (GetOrgSBOMReport)
Returns SBOM reports for **all repositories** belonging to the specified organization, bundled as a single downloadable ZIP file. **Downloading the ZIP file** A successful `200` response returns the SBOMs as a `.zip` archive. How you save the file depends on your HTTP client. **Using cURL** Add the `-o` flag to save the response body directly to a local file: ```bash curl --location 'https://api-<yourfqdn>/public_api/appsec/v1/sbom/organization?orgName=<orgName>&fileType=xml&version=1.6&format=cyclonedx' \ --header 'Authorization: <api_key>' \ --header 'x-xdr-auth-id: <api_key_id>' \ -o ./sbom-org-export.zip ``` This saves the ZIP archive as `sbom-org-export.zip` in the current directory. **Using Postman** After sending the request, click **Send > Download Response** to save the `.zip` file to your local system. **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `orgName` (string, required): Name of the organization (asset owner) for which to retrieve all SBOM reports. To retrieve this value, call `GET /public_api/appsec/v1/repositories` and use the `owner` field from each repository object in the response.; `fileType` (string, default `xml`, enum: json, xml, txt): Define the file type you want to export. For cyclonedx, either json or xml. For spdx, either json or txt.; `version` (string, default `1.6`, enum: 1.4, 1.5, 1.6, 2.3): For cyclonedx, version can be 1.4, 1.5, or 1.6. For spdx, version is 2.3.; `format` (string, default `cyclonedx`, enum: cyclonedx, spdx): Define the SBOM format.
Responses:
- 200: Ok. The SBOM bundle was generated successfully. The response body is a ZIP file containing the SBOM reports for all repositories in the specified organization.
  - (string byte): Binary ZIP archive containing one SBOM file per repository in the organization.

[/only]

[only XDR]

**GET** `/public_api/appsec/v1/sbom/organization` (GetOrgSBOMReport)
Returns SBOM reports for **all repositories** belonging to the specified organization, bundled as a single downloadable ZIP file. **Downloading the ZIP file** A successful `200` response returns the SBOMs as a `.zip` archive. How you save the file depends on your HTTP client. **Using cURL** Add the `-o` flag to save the response body directly to a local file: ```bash curl --location 'https://api-<yourfqdn>/public_api/appsec/v1/sbom/organization?orgName=<orgName>&fileType=xml&version=1.6&format=cyclonedx' \ --header 'Authorization: <api_key>' \ --header 'x-xdr-auth-id: <api_key_id>' \ -o ./sbom-org-export.zip ``` This saves the ZIP archive as `sbom-org-export.zip` in the current directory. **Using Postman** After sending the request, click **Send > Download Response** to save the `.zip` file to your local system. **Required license:** Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `orgName` (string, required): Name of the organization (asset owner) for which to retrieve all SBOM reports. To retrieve this value, call `GET /public_api/appsec/v1/repositories` and use the `owner` field from each repository object in the response.; `fileType` (string, default `xml`, enum: json, xml, txt): Define the file type you want to export. For cyclonedx, either json or xml. For spdx, either json or txt.; `version` (string, default `1.6`, enum: 1.4, 1.5, 1.6, 2.3): For cyclonedx, version can be 1.4, 1.5, or 1.6. For spdx, version is 2.3.; `format` (string, default `cyclonedx`, enum: cyclonedx, spdx): Define the SBOM format.
Responses:
- 200: Ok. The SBOM bundle was generated successfully. The response body is a ZIP file containing the SBOM reports for all repositories in the specified organization.
  - (string byte): Binary ZIP archive containing one SBOM file per repository in the organization.

[/only]

[only CLOUD]

**GET** `/public_api/appsec/v1/sbom/organization` (GetOrgSBOMReport)
Returns SBOM reports for **all repositories** belonging to the specified organization, bundled as a single downloadable ZIP file. **Downloading the ZIP file** A successful `200` response returns the SBOMs as a `.zip` archive. How you save the file depends on your HTTP client. **Using cURL** Add the `-o` flag to save the response body directly to a local file: ```bash curl --location 'https://api-<yourfqdn>/public_api/appsec/v1/sbom/organization?orgName=<orgName>&fileType=xml&version=1.6&format=cyclonedx' \ --header 'Authorization: <api_key>' \ --header 'x-xdr-auth-id: <api_key_id>' \ -o ./sbom-org-export.zip ``` This saves the ZIP archive as `sbom-org-export.zip` in the current directory. **Using Postman** After sending the request, click **Send > Download Response** to save the `.zip` file to your local system. **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `orgName` (string, required): Name of the organization (asset owner) for which to retrieve all SBOM reports. To retrieve this value, call `GET /public_api/appsec/v1/repositories` and use the `owner` field from each repository object in the response.; `fileType` (string, default `xml`, enum: json, xml, txt): Define the file type you want to export. For cyclonedx, either json or xml. For spdx, either json or txt.; `version` (string, default `1.6`, enum: 1.4, 1.5, 1.6, 2.3): For cyclonedx, version can be 1.4, 1.5, or 1.6. For spdx, version is 2.3.; `format` (string, default `cyclonedx`, enum: cyclonedx, spdx): Define the SBOM format.
Responses:
- 200: Ok. The SBOM bundle was generated successfully. The response body is a ZIP file containing the SBOM reports for all repositories in the specified organization.
  - (string byte): Binary ZIP archive containing one SBOM file per repository in the organization.

[/only]
