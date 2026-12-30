# Tenant (UI) workflow

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Business applications > Import applications from a CSV file > Tenant (UI) workflow
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/applications/import-applications-from-a-csv-file/tenant-ui-workflow
Products: cortex-cloud, appsec
Summary: Validate and import an application CSV file in the console.
The import operates in two distinct phases: a validation phase (Phase 1) that checks for formatting errors, and a processing phase (Phase 2) that creates or updates the applications.

#### Step 1: Download the CSV template

1. Navigate to **Application Security > Business Applications**.
2. Select **Create Applications > Import Applications** > and select **Download template** in the Import Applications dialog.\
   **Result**: A file named `application-template.csv` is saved locally. The template contains the header row and one worked example row for each supported selection pattern.

**Note**: The same Import Applications action is reachable from three places: the **Create Applications button** on the applications table, the **New Criteria** button on the criteria table, and the **No Applications Found** empty state on an asset's Applications tab. All three open the identical dialog.

#### Step 2: Build the file

Build every import file from the downloaded template. The header row must match the column contract exactly.

1. Open the downloaded template.
2. Enter one row per application, replacing the examples.
3. Populate the five core columns — name, section (code or run), filterType, provider, and criteriaValues. See reference-b-asset-selection-values.
4. Populate the business metadata columns. See reference-a-csv-column-contract.\
   IMPORTANT: Import cannot change these columns. A row that changes any of them is skipped with P`ARTIAL_KEY_CONFLICT`.
5. (Optional): Populate the remaining 15 columns as needed.These are the columns an import can change on an existing application.\
   **Note**: To update existing applications later, change these values in the same file and import it again. Each row whose key columns are unchanged updates its application instead of creating a new one.
6. Save the file as a **CSV**.

#### Step 3 Import and verify

1. Record a baseline inventory (API only): Before uploading, call `GET /public_api/appsec/v1/application` to record and save your current application names.\
   Note: \* Use the API rather than the tenant (UI), because neither the console nor the import response identifies which applications were created \* This baseline gives you the exact pre-import list so that after the import completes, you can compare the new list against it—any name from your file that doesn't appear in the new list was silently dropped during creation
2. Open the **Import Applications** dialog (see Step 1 of Download the CSV template above) and add the file, either by dragging the file onto the drop zone or by browsing for the file.
3. Select **Upload**.\
   **Note**: Upload is enabled once a valid file is attached.
4. Review the result.

* **If the file is rejected**, nothing is created or updated. Fix the reported errors and upload again
* **If the file is accepted**: The file passes validation and valid rows are queued for background processing. Skipped rows (such as existing duplicates or key conflicts) are noted in the confirmation message

5. **Verify application creation via API (recommended)**: Because background creation silently drops rows whose assets are not yet discovered (with no notification), wait a few minutes and call **GET /public_api/appsec/v1/application**. Compare the returned names against your baseline and CSV file to confirm which applications were actually created.

### Manage imported applications

Manage an imported application the same way as a manually created one:

* In the tenant, navigate to **Application Security> Business Applications > right-click** on an application in the table > select **Edit Application Details**
* API: `PUT /public_api/appsec/v1/application/{applicationId}`
