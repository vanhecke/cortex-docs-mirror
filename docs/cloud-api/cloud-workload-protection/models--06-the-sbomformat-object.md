# Models

Path: Cortex Cloud APIs > Cloud Workload Protection > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-workload-protection/models
Part: 6 of 9
## The SBOMFormat object

```yaml
components:
  schemas:
    SBOMFormat:
      type: string
      enum:
      - json
      - xml
      default: xml
      description: The serialization format of the SBOM document.
```

## The SBOMOutputFormat object

```yaml
components:
  schemas:
    SBOMOutputFormat:
      type: string
      enum:
      - cyclonedx1.4
      - spdx2.3
      - spdx3.0
      default: cyclonedx1.4
      description: The SBOM standard and version.
```

## The SBOMFields object

```yaml
components:
  schemas:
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
```

## The SBOMErrorResponse object

```yaml
components:
  schemas:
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
```

## The SBOMError object

```yaml
components:
  schemas:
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
```

## The SBOMStatusCode object

```yaml
components:
  schemas:
    SBOMStatusCode:
      type: string
      description: The public API response status code (internal, not like the HTTP status code)
      enum:
      - SUCCESS
      - BAD_REQUEST
      - INTERNAL_ERROR
      - ASSET_ID_NOT_FOUND
```

## The CycloneDX14 object

```yaml
components:
  schemas:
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
```

## The SPDX23Document object

```yaml
components:
  schemas:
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
```

