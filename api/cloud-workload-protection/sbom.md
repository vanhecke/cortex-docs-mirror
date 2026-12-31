# SBOM
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-workload-protection/sbom, xdr-api/cloud-workload-protection/sbom, cortex-cloud-api/cloud-workload-protection/sbom

APIs for managing SBOMs

## Get the SBOM of the specified asset

[only XSIAM]

> Get the SBOM (Software Bill of Materials) document of the specified asset. You can choose the SBOM standard (CycloneDX 1.4, SPDX 2.3, or SPDX 3.0), the serialization format (JSON or XML), and which component fields to include.\
> \
> SPDX 3.0 documents are returned as JSON-LD when \`format=json\`, and as RDF/XML when \`format=xml\`.\
> \
> \> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

[/only]

[only XDR]

> Get the SBOM (Software Bill of Materials) document of the specified asset. You can choose the SBOM standard (CycloneDX 1.4, SPDX 2.3, or SPDX 3.0), the serialization format (JSON or XML), and which component fields to include.\
> \
> SPDX 3.0 documents are returned as JSON-LD when \`format=json\`, and as RDF/XML when \`format=xml\`.\
> \
>  \*\*Required license:\*\* Requires the Cortex Cloud Runtime Security add-on.

[/only]

[only CLOUD]

> Get the SBOM (Software Bill of Materials) document of the specified asset. You can choose the SBOM standard (CycloneDX 1.4, SPDX 2.3, or SPDX 3.0), the serialization format (JSON or XML), and which component fields to include.\
> \
> SPDX 3.0 documents are returned as JSON-LD when \`format=json\`, and as RDF/XML when \`format=xml\`.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security. In Cortex Cloud Posture Management, requires the Cortex Cloud Runtime Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `SBOM`

[only XSIAM CLOUD]

**GET** `/public_api/v1/assets/{assetID}/sbom` (get-public_api-v1-assets-assetID-sbom)
Query parameters: `format` (`SBOMFormat`): The serialization format of the SBOM document. Defaults to `xml`, the default format of CycloneDX 1.4 (which is the default `output_format`).; `output_format` (`SBOMOutputFormat`): The SBOM standard and version to use for the document: CycloneDX 1.4, SPDX 2.3, or SPDX 3.0.; `fields` (`SBOMFields`): A comma-separated list of component fields to include in the SBOM, for example `fields=version,purl,license`. If omitted, all fields are exported. `name` and `type` are always included.
Path parameters: `assetID` (string, required): The ID of the asset whose SBOM you want to export.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: OK. The SBOM document is returned in the requested `format` and `output_format`.
  - `SBOM`
  - `SBOM`
- 400: Bad request. A query parameter has an invalid value, or the asset does not support SBOM export.
  - `SBOMErrorResponse`
- 401: The API key provided is invalid or missing.
  - `err_code` (`err_code`)
  - `err_extra` (`err_extra`)
  - `err_msg` (`err_msg`)
- 403: Forbidden. The API key does not have the necessary permissions to access the requested resource.
  - `err_code` (`err_code`)
  - `err_extra` (`err_extra`)
  - `err_msg` (`err_msg`)
- 404: The specified asset was not found.
  - `SBOMErrorResponse`
- 500: An unexpected error occurred while generating the SBOM.
  - `SBOMErrorResponse`

[/only]

[only XDR]

**GET** `/public_api/v1/assets/{assetID}/sbom` (get-public_api-v1-assets-assetID-sbom)
Get the SBOM (Software Bill of Materials) document of the specified asset. You can choose the SBOM standard (CycloneDX 1.4, SPDX 2.3, or SPDX 3.0), the serialization format (JSON or XML), and which component fields to include. SPDX 3.0 documents are returned as JSON-LD when `format=json`, and as RDF/XML when `format=xml`. **Required license:** Requires the Cortex Cloud Runtime Security add-on.
Query parameters: `format` (`SBOMFormat`): The serialization format of the SBOM document. Defaults to `xml`, the default format of CycloneDX 1.4 (which is the default `output_format`).; `output_format` (`SBOMOutputFormat`): The SBOM standard and version to use for the document: CycloneDX 1.4, SPDX 2.3, or SPDX 3.0.; `fields` (`SBOMFields`): A comma-separated list of component fields to include in the SBOM, for example `fields=version,purl,license`. If omitted, all fields are exported. `name` and `type` are always included.
Path parameters: `assetID` (string, required): The ID of the asset whose SBOM you want to export.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: OK. The SBOM document is returned in the requested `format` and `output_format`.
  - `SBOM`
  - `SBOM`
- 400: Bad request. A query parameter has an invalid value, or the asset does not support SBOM export.
  - `SBOMErrorResponse`
- 401: The API key provided is invalid or missing.
  - `err_code` (`err_code`)
  - `err_extra` (`err_extra`)
  - `err_msg` (`err_msg`)
- 403: Forbidden. The API key does not have the necessary permissions to access the requested resource.
  - `err_code` (`err_code`)
  - `err_extra` (`err_extra`)
  - `err_msg` (`err_msg`)
- 404: The specified asset was not found.
  - `SBOMErrorResponse`
- 500: An unexpected error occurred while generating the SBOM.
  - `SBOMErrorResponse`

[/only]

Schemas:
- `SBOMFormat` (string, default `xml`, enum: json, xml): The serialization format of the SBOM document.
  - (string, default `xml`, enum: json, xml): The serialization format of the SBOM document.
- `SBOMOutputFormat` (string, default `cyclonedx1.4`, enum: cyclonedx1.4, spdx2.3, spdx3.0): The SBOM standard and version.
  - (string, default `cyclonedx1.4`, enum: cyclonedx1.4, spdx2.3, spdx3.0): The SBOM standard and version.
- `SBOMFields` (array of string, items enum: name, type, version, author, license, purl, sourcePackage, binaries, isRootVolume, volumeName, volumeFilePath): Component fields to include in the SBOM.
  - (array of string, items enum: name, type, version, author, license, purl, sourcePackage, binaries, isRootVolume, volumeName, volumeFilePath): Component fields to include in the SBOM.
- `SBOM` (): An SBOM document. The structure depends on the requested `output_format`.
  - oneOf:
    - `CycloneDX14`
    - `SPDX23Document`
    - `SPDX30Document`
  - (): An SBOM document. The structure depends on the requested `output_format`.
- `SBOMErrorResponse` (object): Error response schema for a public API endpoint
  - Error response schema for a public API endpoint
  - `error` (`SBOMError`, required)
  - `metadata` (object, required): Error metadata
- `err_code` (string): HTTP response code.
  - (string): HTTP response code.
- `err_extra` (string): Additional information describing the error.
  - (string): Additional information describing the error.
- `err_msg` (string): Error message.
  - (string): Error message.
- `Component` (object): A software component listed in a CycloneDX SBOM.
  - A software component listed in a CycloneDX SBOM.
  - `author` (string): The organization/author of the component.
  - `bom-ref` (string): The reference ID for a component within the SBOM file.
  - `licenses` (array of `LicenseComponent`)
  - `name` (string): The name of the component.
  - `properties` (array of `Property`): Additional data associated with the component.
  - `purl` (string): The component's PURL if it is a package.
  - `type` (string): The type of the component.
  - `version` (string): The version of the component.
- `CycloneDX14` (object): An SBOM document in CycloneDX 1.4 format.
  - An SBOM document in CycloneDX 1.4 format.
  - `bomFormat` (string): The format of the SBOM.
  - `components` (array of `Component`): The components of the SBOM.
  - `metadata` (`Metadata`)
  - `serialNumber` (string): A unique identifier of the SBOM.
  - `specVersion` (string): The specification version of the SBOM.
  - `version` (integer): The version of the SBOM.
  - `xmlns` (string): The XML namespace.
- `LicenseComponent` (object): A license that applies to a component.
  - A license that applies to a component.
  - `license` (object): The license of the component.
    - allOf:
      - `LicenseEntry`
    - (object): The license of the component.
- `LicenseEntry` (object): License details for a component.
  - License details for a component.
  - `id` (string): The license ID of the component.
  - `name` (string): The license name of the component.
- `Metadata` (object): Metadata about a CycloneDX SBOM.
  - Metadata about a CycloneDX SBOM.
  - `authors` (array of `MetadataAuthor`): Entities responsible for creating the SBOM.
  - `component` (): The entity for which the SBOM file was generated.
    - allOf:
      - `Component`
    - (): The entity for which the SBOM file was generated.
  - `timestamp` (string date-time): The creation time of the SBOM.
- `MetadataAuthor` (object): An author of a CycloneDX SBOM.
  - An author of a CycloneDX SBOM.
  - `name` (string): The name of the author that generated the BOM file.
- `Property` (object): A name-value property of a component.
  - A name-value property of a component.
  - `name` (string): The name of the property.
  - `value` (string): The value of the property.
- `SBOMError` (object): Error response schema for a public API endpoint
  - Error response schema for a public API endpoint
  - `code` (`SBOMStatusCode`, required)
  - `message` (string, required): The error message
- `SBOMStatusCode` (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)
  - (string, enum: SUCCESS, BAD_REQUEST, INTERNAL_ERROR, ASSET_ID_NOT_FOUND): The public API response status code (internal, not like the HTTP status code)
- `SPDX23Annotation` (object): An annotation on an SPDX 2.3 package.
  - An annotation on an SPDX 2.3 package.
  - `annotationDate` (string): The date of the annotation.
  - `annotationType` (string): The type of annotation (e.g. OTHER).
  - `annotator` (string): The annotator (e.g. Tool name).
  - `comment` (string): The annotation comment.
- `SPDX23CreationInfo` (object): Creation metadata for the SPDX 2.3 document.
  - Creation metadata for the SPDX 2.3 document.
  - `created` (string, required): The date and time the SPDX document was created (ISO 8601).
  - `creators` (array of string, required): Identifies who or what created the SPDX document.
- `SPDX23Document` (object): An SPDX 2.3 document following the SPDX specification.
  - An SPDX 2.3 document following the SPDX specification.
  - `SPDXID` (string, required): The unique SPDX identifier for this document element.
  - `creationInfo` (`SPDX23CreationInfo`, required)
  - `dataLicense` (string, required): The data license for the SPDX document (always CC0-1.0).
  - `documentNamespace` (string, required): A unique URI for this SPDX document.
  - `name` (string, required): The name of this SPDX document.
  - `packages` (array of `SPDX23Package`): The list of packages described in this document.
  - `relationships` (array of `SPDX23Relationship`): The relationships between SPDX elements.
  - `spdxVersion` (string, required): The SPDX specification version (e.g. SPDX-2.3).
- `SPDX23ExternalRef` (object): An external reference for an SPDX 2.3 package.
  - An external reference for an SPDX 2.3 package.
  - `referenceCategory` (string, required): The category of the external reference (e.g. PACKAGE-MANAGER).
  - `referenceLocator` (string, required): The unique string identifying the external reference.
  - `referenceType` (string, required): The type of the external reference (e.g. purl).
- `SPDX23Package` (object): An SPDX 2.3 package element.
  - An SPDX 2.3 package element.
  - `SPDXID` (string, required): The unique identifier for this package within the document.
  - `annotations` (array of `SPDX23Annotation`): Annotations on the package.
  - `copyrightText` (string, required): The copyright holder of the package.
  - `downloadLocation` (string, required): The download URL or PURL for the package.
  - `externalRefs` (array of `SPDX23ExternalRef`): References to external sources of additional information.
  - `filesAnalyzed` (boolean): Whether the file content of this package has been analyzed.
  - `licenseConcluded` (string): The license the SPDX document creator has concluded as governing the package.
  - `licenseDeclared` (string): The license identified in the package itself.
  - `name` (string, required): The full name of the package.
  - `primaryPackagePurpose` (string): The primary purpose of the package (e.g. LIBRARY, APPLICATION, CONTAINER).
  - `supplier` (string): The actual distribution source for the package.
  - `versionInfo` (string): The version of the package.
- `SPDX23Relationship` (object): A relationship between two SPDX 2.3 elements.
  - A relationship between two SPDX 2.3 elements.
  - `relatedSpdxElement` (string, required): The SPDX identifier of the element on the right side.
  - `relationshipType` (string, required): The type of relationship (e.g. DESCRIBES, GENERATED_FROM).
  - `spdxElementId` (string, required): The SPDX identifier of the element on the left side.
- `SPDX30Document` (): An SPDX 3.0 document. JSON serialization uses JSON-LD format (SPDX30JsonLdDocument). XML serialization uses RDF/XML format (SPDX30RdfXmlDocument).
  - oneOf:
    - `SPDX30JsonLdDocument`
    - `SPDX30RdfXmlDocument`
  - (): An SPDX 3.0 document. JSON serialization uses JSON-LD format (SPDX30JsonLdDocument). XML serialization uses RDF/XML format (SPDX30RdfXmlDocument).
- `SPDX30ExternalIdentifier` (object): An external identifier for an SPDX 3.0 element.
  - An external identifier for an SPDX 3.0 element.
  - `externalIdentifierType` (string, required): The type of external identifier (e.g. packageUrl).
  - `identifier` (string, required): The identifier value.
  - `type` (string, required): Always ExternalIdentifier.
- `SPDX30GraphElement` (object): A generic SPDX 3.0 graph element. The type field determines the element kind.
  - A generic SPDX 3.0 graph element. The type field determines the element kind.
  - `@id` (string): The blank node identifier (used by CreationInfo).
  - `created` (string): The creation timestamp.
  - `createdBy` (array of string): References to agents that created this element.
  - `createdUsing` (array of string): References to tools used to create this element.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `element` (array of string): References to all elements in the document.
  - `externalIdentifier` (array of `SPDX30ExternalIdentifier`): External identifiers for the element.
  - `from` (string): The source element of the relationship.
  - `name` (string): The name of the element.
  - `namespaceMap` (array of `SPDX30NamespaceMap`): Namespace mappings for the document.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (array of string): References to root elements of the document.
  - `simplelicensing_licenseText` (string): The license text for a listed license.
  - `software_copyrightText` (string): The copyright text of the software package.
  - `software_downloadLocation` (string): The download location of the software package.
  - `software_packageUrl` (string): The Package URL (purl) of the software package.
  - `software_packageVersion` (string): The version of the software package.
  - `software_primaryPurpose` (string): The primary purpose of the software package.
  - `spdxId` (string): The SPDX identifier for this element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (array of string): The target elements of the relationship.
  - `type` (string): The SPDX 3.0 element type (e.g. CreationInfo, software_Package, Relationship, SpdxDocument).
- `SPDX30JsonLdDocument` (object): An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
  - `@context` (string, required): The JSON-LD context URI.
  - `@graph` (array of `SPDX30GraphElement`, required): The graph of SPDX 3.0 elements.
- `SPDX30NamespaceMap` (object): A namespace mapping for an SPDX 3.0 document.
  - A namespace mapping for an SPDX 3.0 document.
  - `namespace` (string): The namespace URI.
  - `prefix` (string): The namespace prefix.
  - `type` (string): Always NamespaceMap.
- `SPDX30RdfDescription` (object): An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.
  - `about` (string): The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
  - `copyrightText` (string): The copyright text of the software package.
  - `created` (string): The creation timestamp.
  - `createdBy` (string): Reference to the creator agent.
  - `createdUsing` (string): Reference to the tool used for creation.
  - `creationInfo` (string): Reference to the creation info element.
  - `dataLicense` (string): The data license for the document.
  - `downloadLocation` (string): The download location of the software package.
  - `element` (array of string): References to elements in the document.
  - `externalIdentifierType` (string): The type of external identifier.
  - `from` (string): The source element of a relationship.
  - `identifier` (string): The identifier value.
  - `licenseText` (string): The license text for a listed license.
  - `name` (string): The name of the element.
  - `nodeID` (string): The blank node identifier (e.g. creationInfo).
  - `packageUrl` (string): The Package URL (purl) of the software package.
  - `packageVersion` (string): The version of the software package.
  - `primaryPurpose` (string): The primary purpose of the software package.
  - `relationshipType` (string): The type of relationship.
  - `rootElement` (string): Reference to the root element.
  - `specVersion` (string): The SPDX specification version.
  - `suppliedBy` (string): Reference to the supplier agent.
  - `to` (string): The target element of a relationship.
  - `type` (`SPDX30RdfType`)
- `SPDX30RdfType` (object): RDF type element indicating the SPDX element type.
  - RDF type element indicating the SPDX element type.
  - `resource` (string): The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).
- `SPDX30RdfXmlDocument` (object): SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).
  - `descriptions` (array of `SPDX30RdfDescription`): The RDF Description elements representing SPDX 3.0 graph nodes.
