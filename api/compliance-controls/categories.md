# Categories
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/categories, xdr-api/compliance-controls/categories, cortex-cloud-api/compliance-controls/categories

Operations for retrieving categories and subcategories

## Get categories and subcategories (v1)

[only XSIAM]

> Retrieve available compliance control categories and subcategories.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Retrieve available compliance control categories and subcategories.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Retrieve available compliance control categories and subcategories.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Categories`

**POST** `/public_api/v1/compliance/get_control_categories_and_subcategories` (getCategoriesAndSubcategories)
Request body (application/json, required):
- `request_data` (object)
Responses:
- 200: Successfully retrieved categories and subcategories
  - `reply` (object)
    - `data` (object)
      - `categories` (array of string): Available control categories
      - `subcategories` (array of string): Available control subcategories
- 500: Internal server error
  - `Error`

Schemas:
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
