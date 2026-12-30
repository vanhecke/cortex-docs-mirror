# Investigate artifacts, prioritize, and remediate

Path: Cortex Cloud Application Security > Software supply chain security > Trustchain Center > Investigate artifacts, prioritize, and remediate
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/trustchain-center/investigate-artifacts-prioritize-and-remediate
Products: cortex-cloud, appsec
Summary: Move from a low trust score to specific fixes and confirm remediation.
Use this operational workflow to move from a low trust reading to identifying specific findings, ranking them by trust uplift, fixing them at the source, and confirming remediation: **Scope the dashboard → find where risk sits → inspect the affected images → fix → confirm**.

#### Step 1: Scope the dashboard

1. Select **Supply Chain Security > Overview > Trustchain Center**.
2. Set the scope with the controls described in [Filters](understand-trustchain-center-dashboard.md). Choose one or more applications in **All applications** (n), or leave it unset for the whole tenant. Then set the time range, and add filters if needed.
3. Leave **Include unmapped Findings** **OFF**, so the finding tables you open keep your scope.
4. Write down the scope. A score is only comparable with a later reading taken under the same scope.

#### Step 2: Find where risk sits

1. In Trust Factors, find the category with the most findings and route it to the team that owns it:

* **SBOM Risks**: Application development
* **Dev Environment**: Platform and DevOps
* **Attestation Risks**: Build and release engineering

2. Select **Trust Factors** to open the Supply Chain Security **All Findings** table, filtered to that category and your scope.
3. In **Risk Hotspots Across the Supply Chain**, start with any Dense phase. Select the phase, or a severity on its card, to open the Supply Chain Security **All Findings** table filtered to that phase.

**Tip**: To see findings on unscored images, add the Trust level filter set to N/A before you select a category or phase.

#### Step 3: Inspect the affected images

1. In the **Score** widget, select a trust level (for example, Low or N/A) to open the **All Compute Assets inventory** filtered to that level. You can also select the **n / total Artifacts calculated** line to open every image the score covers, scored and N/A, within your dashboard filters .
2. Select an image to open its side panel and see its **Trust Score** in **Overview** (a field).
3. Click **Trust Score** to open the **Code to Cloud** tab. The **Finding Contribution** column in the table shows how much each finding lowers the score.

#### Step 4: Fix

Choose the list to work from:

* **Recommended High-Impact Actions**: ordered by trust uplift. Use when you want the fastest rise in the Trust Score. Covers scored images only
* **Supply Chain Security All Findings table** (opened in Step 2): Ordered by severity. Use when you are working the full backlog, including findings on N/A images

**To work from Recommended High-Impact Actions**:

1. Select the tab for the category you are fixing: SBOM, Environment, or Attestation.
2. Start with the fix with the highest trust uplift. A medium-severity fix on dozens of images often raises the score more than a critical fix on one image.
3. Select **View details** for the evidence, affected images, and remediation guidance.

Note: Trust uplift is calculated per fix. Do not add uplifts together: two fixes can affect the same images.

**To work from the findings table**: Sort by severity, then route each finding to the team that owns its category (see Step 2).

#### Step 5: Confirm the fix

Keep the scope from Step 1, then:

1. Open the Supply Chain Security **All Findings** table and confirm the finding is gone.
2. Check that the Score has risen, or that the coverage line reflects the new scan.

Confirm in the findings table, not in Recommended High-Impact Actions. A finding can drop off that shortlist because another fix now ranks higher, not because it was fixed.

**Note**: A finding clears only after the next scan of the repository or pipeline. Merging a fix or closing a ticket does not clear it from the dashboard.
