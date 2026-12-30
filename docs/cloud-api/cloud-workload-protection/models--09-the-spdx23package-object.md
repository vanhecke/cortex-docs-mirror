# Models

Path: Cortex Cloud APIs > Cloud Workload Protection > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-workload-protection/models
Part: 9 of 9
## The SPDX23Package object

```yaml
components:
  schemas:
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
```

## The SPDX23Relationship object

```yaml
components:
  schemas:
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

## The SPDX23Annotation object

```yaml
components:
  schemas:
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
```

## The SPDX23ExternalRef object

```yaml
components:
  schemas:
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
```

## The Component object

```yaml
components:
  schemas:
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

## The Metadata object

```yaml
components:
  schemas:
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

## The MetadataAuthor object

```yaml
components:
  schemas:
    MetadataAuthor:
      type: object
      properties:
        name:
          type: string
          nullable: true
          description: The name of the author that generated the BOM file.
      description: An author of a CycloneDX SBOM.
```

## The LicenseComponent object

```yaml
components:
  schemas:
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
```

## The Property object

```yaml
components:
  schemas:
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

## The LicenseEntry object

```yaml
components:
  schemas:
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
```
