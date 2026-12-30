# SBOM

Path: Cortex Cloud APIs > Cloud Workload Protection > SBOM
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-workload-protection/sbom
Part: 3 of 3
```yaml
paths:
  "/public_api/v1/assets/{assetID}/sbom":
    get:
      tags:
      - SBOM
      summary: Get the SBOM of the specified asset
      description: |-
        Get the SBOM (Software Bill of Materials) document of the specified asset. You can choose the SBOM standard (CycloneDX 1.4, SPDX 2.3, or SPDX 3.0), the serialization format (JSON or XML), and which component fields to include.

        SPDX 3.0 documents are returned as JSON-LD when `format=json`, and as RDF/XML when `format=xml`.

        **Required license:** Cortex Cloud Runtime Security. In Cortex Cloud Posture Management, requires the Cortex Cloud Runtime Security add-on.
      operationId: get-public_api-v1-assets-assetID-sbom
      parameters:
      - name: format
        in: query
        description: The serialization format of the SBOM document. Defaults to `xml`, the default format of CycloneDX 1.4 (which is the default `output_format`).
        schema:
          "$ref": "#/components/schemas/SBOMFormat"
      - name: output_format
        in: query
        description: 'The SBOM standard and version to use for the document: CycloneDX 1.4, SPDX 2.3, or SPDX 3.0.'
        schema:
          "$ref": "#/components/schemas/SBOMOutputFormat"
      - name: fields
        in: query
        description: A comma-separated list of component fields to include in the SBOM, for example `fields=version,purl,license`. If omitted, all fields are exported. `name` and `type` are always included.
        style: form
        explode: false
        schema:
          "$ref": "#/components/schemas/SBOMFields"
      - name: assetID
        in: path
        description: The ID of the asset whose SBOM you want to export.
        required: true
        schema:
          type: string
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      responses:
        '200':
          description: OK. The SBOM document is returned in the requested `format` and `output_format`.
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/SBOM"
            application/xml; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/SBOM"
        '400':
          description: Bad request. A query parameter has an invalid value, or the asset does not support SBOM export.
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/SBOMErrorResponse"
        '401':
          description: The API key provided is invalid or missing.
          content:
            application/json:
              schema:
                type: object
                properties:
                  err_code:
                    "$ref": "#/components/schemas/err_code"
                  err_msg:
                    "$ref": "#/components/schemas/err_msg"
                  err_extra:
                    "$ref": "#/components/schemas/err_extra"
        '403':
          description: Forbidden. The API key does not have the necessary permissions to access the requested resource.
          content:
            application/json:
              schema:
                type: object
                properties:
                  err_code:
                    "$ref": "#/components/schemas/err_code"
                  err_msg:
                    "$ref": "#/components/schemas/err_msg"
                  err_extra:
                    "$ref": "#/components/schemas/err_extra"
        '404':
          description: The specified asset was not found.
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/SBOMErrorResponse"
        '500':
          description: An unexpected error occurred while generating the SBOM.
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/SBOMErrorResponse"
components:
  schemas:
    SBOMFormat:
      type: string
      enum:
      - json
      - xml
      default: xml
      description: The serialization format of the SBOM document.
    SBOMOutputFormat:
      type: string
      enum:
      - cyclonedx1.4
      - spdx2.3
      - spdx3.0
      default: cyclonedx1.4
      description: The SBOM standard and version.
    SBOMFields:
      type: array
      items:
        type: string
        enum:
        - name
        - type
        - version
        - author
        - license
        - purl
        - sourcePackage
        - binaries
        - isRootVolume
        - volumeName
        - volumeFilePath
      description: Component fields to include in the SBOM.
    SBOM:
      oneOf:
      - "$ref": "#/components/schemas/CycloneDX14"
      - "$ref": "#/components/schemas/SPDX23Document"
      - "$ref": "#/components/schemas/SPDX30Document"
      description: An SBOM document. The structure depends on the requested `output_format`.
    CycloneDX14:
      xml:
        name: bom
      type: object
      properties:
        xmlns:
          type: string
          xml:
            attribute: true
          description: The XML namespace.
        bomFormat:
          type: string
          description: The format of the SBOM.
        specVersion:
          type: string
          description: The specification version of the SBOM.
        serialNumber:
          xml:
            attribute: true
          type: string
          description: A unique identifier of the SBOM.
        version:
          xml:
            attribute: true
          type: integer
          description: The version of the SBOM.
        metadata:
          "$ref": "#/components/schemas/Metadata"
        components:
          xml:
            name: components
            wrapped: true
          type: array
          items:
            "$ref": "#/components/schemas/Component"
          description: The components of the SBOM.
      description: An SBOM document in CycloneDX 1.4 format.
    Metadata:
      xml:
        name: metadata
      type: object
      properties:
        timestamp:
          type: string
          format: date-time
          description: The creation time of the SBOM.
        authors:
          xml:
            name: authors
            wrapped: true
          type: array
          items:
            "$ref": "#/components/schemas/MetadataAuthor"
          description: Entities responsible for creating the SBOM.
        component:
          allOf:
          - "$ref": "#/components/schemas/Component"
          description: The entity for which the SBOM file was generated.
      description: Metadata about a CycloneDX SBOM.
    MetadataAuthor:
      type: object
      properties:
        name:
          type: string
          nullable: true
          description: The name of the author that generated the BOM file.
      description: An author of a CycloneDX SBOM.
    Component:
      xml:
        name: component
      type: object
      properties:
        bom-ref:
          xml:
            attribute: true
          type: string
          description: The reference ID for a component within the SBOM file.
        type:
          xml:
            attribute: true
          type: string
          description: The type of the component.
        name:
          type: string
          description: The name of the component.
        version:
          type: string
          description: The version of the component.
        author:
          xml:
            attribute: true
          type: string
          description: The organization/author of the component.
        licenses:
          type: array
          items:
            "$ref": "#/components/schemas/LicenseComponent"
        purl:
          type: string
          description: The component's PURL if it is a package.
        properties:
          xml:
            name: properties
            wrapped: true
          type: array
          items:
            "$ref": "#/components/schemas/Property"
          description: Additional data associated with the component.
      description: A software component listed in a CycloneDX SBOM.
    LicenseComponent:
      type: object
      properties:
        license:
          type: object
          allOf:
          - "$ref": "#/components/schemas/LicenseEntry"
          nullable: true
          description: The license of the component.
      description: A license that applies to a component.
    LicenseEntry:
      type: object
      properties:
        id:
          type: string
          description: The license ID of the component.
        name:
          type: string
          description: The license name of the component.
      description: License details for a component.
    Property:
      xml:
        name: property
      type: object
      properties:
        name:
          xml:
            attribute: true
          type: string
          description: The name of the property.
        value:
          xml:
            name: value
          type: string
          description: The value of the property.
      description: A name-value property of a component.
    SPDX23Document:
      xml:
        name: Document
      type: object
      description: An SPDX 2.3 document following the SPDX specification.
      properties:
        spdxVersion:
          type: string
          description: The SPDX specification version (e.g. SPDX-2.3).
        dataLicense:
          type: string
          description: The data license for the SPDX document (always CC0-1.0).
        SPDXID:
          type: string
          description: The unique SPDX identifier for this document element.
        name:
          type: string
          description: The name of this SPDX document.
        documentNamespace:
          type: string
          description: A unique URI for this SPDX document.
        creationInfo:
          "$ref": "#/components/schemas/SPDX23CreationInfo"
        packages:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX23Package"
          description: The list of packages described in this document.
        relationships:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX23Relationship"
          description: The relationships between SPDX elements.
      required:
      - spdxVersion
      - dataLicense
      - SPDXID
      - name
      - documentNamespace
      - creationInfo
    SPDX23CreationInfo:
      type: object
      description: Creation metadata for the SPDX 2.3 document.
      properties:
        created:
          type: string
          description: The date and time the SPDX document was created (ISO 8601).
        creators:
          type: array
          items:
            type: string
          description: Identifies who or what created the SPDX document.
      required:
      - created
      - creators
    SPDX23Package:
      xml:
        name: packages
      type: object
      description: An SPDX 2.3 package element.
      properties:
        SPDXID:
          type: string
          description: The unique identifier for this package within the document.
        name:
          type: string
          description: The full name of the package.
        versionInfo:
          type: string
          description: The version of the package.
        supplier:
          type: string
          description: The actual distribution source for the package.
        downloadLocation:
          type: string
          description: The download URL or PURL for the package.
        filesAnalyzed:
          type: boolean
          description: Whether the file content of this package has been analyzed.
        licenseConcluded:
          type: string
          description: The license the SPDX document creator has concluded as governing the package.
        licenseDeclared:
          type: string
          description: The license identified in the package itself.
        copyrightText:
          type: string
          description: The copyright holder of the package.
        primaryPackagePurpose:
          type: string
          description: The primary purpose of the package (e.g. LIBRARY, APPLICATION, CONTAINER).
        externalRefs:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX23ExternalRef"
          description: References to external sources of additional information.
        annotations:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX23Annotation"
          description: Annotations on the package.
      required:
      - SPDXID
      - name
      - downloadLocation
      - copyrightText
    SPDX23ExternalRef:
      xml:
        name: externalRefs
      type: object
      description: An external reference for an SPDX 2.3 package.
      properties:
        referenceCategory:
          type: string
          description: The category of the external reference (e.g. PACKAGE-MANAGER).
        referenceType:
          type: string
          description: The type of the external reference (e.g. purl).
        referenceLocator:
          type: string
          description: The unique string identifying the external reference.
      required:
      - referenceCategory
      - referenceType
      - referenceLocator
    SPDX23Annotation:
      xml:
        name: annotations
      type: object
      description: An annotation on an SPDX 2.3 package.
      properties:
        annotationDate:
          type: string
          description: The date of the annotation.
        annotationType:
          type: string
          description: The type of annotation (e.g. OTHER).
        annotator:
          type: string
          description: The annotator (e.g. Tool name).
        comment:
          type: string
          description: The annotation comment.
    SPDX23Relationship:
      xml:
        name: relationships
      type: object
      description: A relationship between two SPDX 2.3 elements.
      properties:
        spdxElementId:
          type: string
          description: The SPDX identifier of the element on the left side.
        relationshipType:
          type: string
          description: The type of relationship (e.g. DESCRIBES, GENERATED_FROM).
        relatedSpdxElement:
          type: string
          description: The SPDX identifier of the element on the right side.
      required:
      - spdxElementId
      - relationshipType
      - relatedSpdxElement
    SPDX30Document:
      oneOf:
      - "$ref": "#/components/schemas/SPDX30JsonLdDocument"
      - "$ref": "#/components/schemas/SPDX30RdfXmlDocument"
      description: 'An SPDX 3.0 document. JSON serialization uses JSON-LD format (SPDX30JsonLdDocument). XML serialization uses RDF/XML format (SPDX30RdfXmlDocument).

        '
    SPDX30JsonLdDocument:
      type: object
      description: An SPDX 3.0 document in JSON-LD serialization with @context and @graph.
      properties:
        "@context":
          type: string
          description: The JSON-LD context URI.
        "@graph":
          type: array
          items:
            "$ref": "#/components/schemas/SPDX30GraphElement"
          description: The graph of SPDX 3.0 elements.
      required:
      - "@context"
      - "@graph"
    SPDX30GraphElement:
      type: object
      description: A generic SPDX 3.0 graph element. The type field determines the element kind.
      properties:
        type:
          type: string
          description: The SPDX 3.0 element type (e.g. CreationInfo, software_Package, Relationship, SpdxDocument).
        "@id":
          type: string
          description: The blank node identifier (used by CreationInfo).
        spdxId:
          type: string
          description: The SPDX identifier for this element.
        creationInfo:
          type: string
          description: Reference to the creation info element.
        name:
          type: string
          description: The name of the element.
        specVersion:
          type: string
          description: The SPDX specification version.
        created:
          type: string
          description: The creation timestamp.
        createdBy:
          type: array
          items:
            type: string
          description: References to agents that created this element.
        createdUsing:
          type: array
          items:
            type: string
          description: References to tools used to create this element.
        dataLicense:
          type: string
          description: The data license for the document.
        rootElement:
          type: array
          items:
            type: string
          description: References to root elements of the document.
        element:
          type: array
          items:
            type: string
          description: References to all elements in the document.
        namespaceMap:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX30NamespaceMap"
          description: Namespace mappings for the document.
        software_packageVersion:
          type: string
          description: The version of the software package.
        suppliedBy:
          type: string
          description: Reference to the supplier agent.
        software_downloadLocation:
          type: string
          description: The download location of the software package.
        software_packageUrl:
          type: string
          description: The Package URL (purl) of the software package.
        software_primaryPurpose:
          type: string
          description: The primary purpose of the software package.
        software_copyrightText:
          type: string
          description: The copyright text of the software package.
        externalIdentifier:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX30ExternalIdentifier"
          description: External identifiers for the element.
        simplelicensing_licenseText:
          type: string
          description: The license text for a listed license.
        relationshipType:
          type: string
          description: The type of relationship.
        from:
          type: string
          description: The source element of the relationship.
        to:
          type: array
          items:
            type: string
          description: The target elements of the relationship.
    SPDX30NamespaceMap:
      type: object
      description: A namespace mapping for an SPDX 3.0 document.
      properties:
        type:
          type: string
          description: Always NamespaceMap.
        prefix:
          type: string
          description: The namespace prefix.
        namespace:
          type: string
          description: The namespace URI.
    SPDX30ExternalIdentifier:
      type: object
      description: An external identifier for an SPDX 3.0 element.
      properties:
        type:
          type: string
          description: Always ExternalIdentifier.
        externalIdentifierType:
          type: string
          description: The type of external identifier (e.g. packageUrl).
        identifier:
          type: string
          description: The identifier value.
      required:
      - type
      - externalIdentifierType
      - identifier
    SPDX30RdfXmlDocument:
      xml:
        name: rdf:RDF
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: 'SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).

        '
      properties:
        descriptions:
          type: array
          xml:
            wrapped: false
          items:
            "$ref": "#/components/schemas/SPDX30RdfDescription"
          description: The RDF Description elements representing SPDX 3.0 graph nodes.
    SPDX30RdfDescription:
      xml:
        name: rdf:Description
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: 'An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.

        '
      properties:
        about:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
        nodeID:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: The blank node identifier (e.g. creationInfo).
        type:
          "$ref": "#/components/schemas/SPDX30RdfType"
        specVersion:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The SPDX specification version.
        created:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The creation timestamp.
        createdBy:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the creator agent.
        createdUsing:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the tool used for creation.
        name:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The name of the element.
        creationInfo:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the creation info element.
        dataLicense:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The data license for the document.
        rootElement:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the root element.
        element:
          type: array
          items:
            type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: References to elements in the document.
        suppliedBy:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the supplier agent.
        from:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The source element of a relationship.
        to:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The target element of a relationship.
        relationshipType:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The type of relationship.
        externalIdentifierType:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The type of external identifier.
        identifier:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The identifier value.
        packageVersion:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The version of the software package.
        downloadLocation:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The download location of the software package.
        packageUrl:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The Package URL (purl) of the software package.
        primaryPurpose:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The primary purpose of the software package.
        copyrightText:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The copyright text of the software package.
        licenseText:
          type: string
          xml:
            prefix: ns3
            namespace: https://spdx.org/rdf/3.0.1/terms/SimpleLicensing/
          description: The license text for a listed license.
    SPDX30RdfType:
      xml:
        name: rdf:type
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: RDF type element indicating the SPDX element type.
      properties:
        resource:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: 'The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).

            '
    SBOMErrorResponse:
      description: Error response schema for a public API endpoint
      type: object
      required:
      - error
      - metadata
      properties:
        error:
          "$ref": "#/components/schemas/SBOMError"
        metadata:
          type: object
          description: Error metadata
    SBOMError:
      description: Error response schema for a public API endpoint
      type: object
      required:
      - code
      - message
      properties:
        code:
          "$ref": "#/components/schemas/SBOMStatusCode"
        message:
          type: string
          description: The error message
    SBOMStatusCode:
      type: string
      description: The public API response status code (internal, not like the HTTP status code)
      enum:
      - SUCCESS
      - BAD_REQUEST
      - INTERNAL_ERROR
      - ASSET_ID_NOT_FOUND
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
