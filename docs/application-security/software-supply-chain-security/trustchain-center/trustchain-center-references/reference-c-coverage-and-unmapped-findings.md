# Reference C: Coverage and unmapped findings

Path: Cortex Cloud Application Security > Software supply chain security > Trustchain Center > TrustChain Center references > Reference C: Coverage and unmapped findings
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/trustchain-center/trustchain-center-references/reference-c-coverage-and-unmapped-findings
Products: cortex-cloud, appsec
Summary: What the dashboard includes, and why some findings are unmapped.
Two distinct concepts govern what Trustchain Center includes. Both stem from code-to-cloud traceability, and confusing them leads to misreading the dashboard.

**Artifact coverage applies to the Trust Score**. The coverage line beneath the score reports how many artifacts the score is calculated from against the total identified. Artifacts with no code-to-cloud trace carry no Trust Score and are excluded from the average. A score covering a minority of artifacts describes only that minority.

**Unmapped findings applies to the SDLC Risk Map**. An unmapped finding is open and real, but is not attached to a specific artifact because no code-to-cloud trace connects the finding to an existing image. The Include unmapped Findings toggle determines whether these findings contribute to the phase counts and to the density calculation.

**Include unmapped Findings** is OFF by default. The map therefore opens showing only findings with a confirmed artifact trace, filtered by the dashboard filters, which is the stricter view and the correct basis for artifact-centric and application-scoped remediation. Turn the toggle on to see total open risk per phase across the tenant. With the toggle on, the map ignores every dashboard filter, including Business application, and the Runtime card reports every deployed artifact in the tenant.

**Density bands** can differ between the two views for the same environment. Confirm the toggle position before comparing a reading with a colleague or with an earlier observation — two operators reading different toggle positions will disagree about the environment without either being wrong.

**The artifact population excludes base images**. A base image is a layer that other images are built from rather than an image your organization delivers, so base images are outside the population this page reports on. A base image therefore appears in neither the coverage line nor the artifact counts, even where the base image is present in your registries.

**Caution**: Base images were counted in the artifact population in an earlier release, under the Build container type. A reading taken before that change is not comparable with a current reading, because the two describe different populations. Establish that a historical comparison spans a single population before treating a movement as a trend.

IMPORTANT: A large unmapped population indicates a code-to-cloud traceability gap, not an absence of risk. Closing that gap changes both the Trust Score coverage and the map, without any finding being remediated. Establishing code-to-cloud traceability is an onboarding and scanner-enablement activity performed by an AppSec practitioner; see code-to-cloud. Confirm the gap is closing by watching the coverage line beneath the Trust Score and the size of the unmapped population, not by watching the score itself.
