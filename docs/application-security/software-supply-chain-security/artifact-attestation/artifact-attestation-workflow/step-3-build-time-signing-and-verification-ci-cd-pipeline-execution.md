# Step 3: Build-time signing and verification (CI/CD pipeline execution)

Path: Cortex Cloud Application Security > Software supply chain security > Artifact attestation > Artifact attestation workflow > Step 3: Build-time signing and verification (CI/CD pipeline execution)
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/artifact-attestation/artifact-attestation-workflow/step-3-build-time-signing-and-verification-ci-cd-pipeline-execution
Products: cortex-cloud, appsec
Summary: Sign container image digests during builds and verify them before deployment.
Cryptographically sign container image digests during pipeline builds and verify them before deployment.

**Frequency:** Runs automatically on every code push or release build.

### Step 3.1: Configure pipeline secrets

Store the private key generated during onboarding (Step 1.1) and API credentials securely inside your CI/CD platform secret store.

#### ❌ Option A: Tenant (UI)
**Not supported**. Manage secrets in your CI/CD provider, such as GitHub Secrets or GitLab CI/CD Variables.

#### ❌ Option B: API
**Not supported**. Manage secret storage through your CI/CD platform API or vault.

#### ✅ Option C: CI/CD secret vault
Configure the following required environment variables in your pipeline secret manager:

* **`COSIGN_PRIVATE_KEY`:** Full contents of `demo-signing.key` from [Step 1.1](step-1-trust-onboarding-initial-key-setup-and-registration.md)
* **`COSIGN_PASSWORD`:** Password that encrypts the private key
* **`CORTEX_API_KEY` and `CORTEX_API_KEY_ID`:** Platform credentials from **Settings** → **Configurations** → **API Keys**

### Step 3.2: Build and push the container image

Build the container image and push it to your container registry before attempting signature creation.

#### ❌ Option A: Tenant (UI)
**Not supported**. Run build and push commands on a build runner or local workstation.

#### ❌ Option B: API
**Not supported**. Use a container engine such as Docker, BuildKit, or Kaniko.

#### ✅ Option C: CLI (Docker / Runner Build)
Build and push the image. Then capture its immutable digest reference:

```bash
docker build -t "$IMAGE\_REPOSITORY:$TAG" .

docker push "$IMAGE\_REPOSITORY:$TAG"

IMAGE\_DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE\_REPOSITORY:$TAG")
```

> **Danger:** Sign the immutable `@sha256:` digest. Do not sign mutable tags such as `:latest`.

### Step 3.3: Sign the artifact image digest

Sign the pushed container image digest using the private key configured in **Step 3.1** and upload the signature to the registry.

#### ❌ Option A: Tenant (UI)
**Not supported**. Cryptographic signing requires private-key access on a build runner.

#### ❌ Option B: API
**Not supported**. Run signing operations on the build runner to protect the private key.

#### ✅ Option C: CLI
Run the signing command against the immutable digest:

```bash
COSIGN\_PASSWORD="$COSIGN\_PASSWORD" cortexcli attest sign \\
\--upload \\
\--image "$IMAGE\_DIGEST" \\
\--key /tmp/cosign.key
```

**Result:** The registry stores `.sig` signature and `.att` provenance-attestation entries next to the image digest.

### Step 3.4: Verify cryptographic signatures

Verify that a container image digest possesses a valid signature corresponding to a public key registered in Step 1.5: Register the public key.

#### ❌ Option A: Tenant (UI)
**Not supported**.

#### ❌ Option B: API
**Not supported**. Verify runtime signatures directly on deployment nodes using the CLI.

#### ✅ Option C: CLI
Submit the image digest and public key from [Step 1.1](step-1-trust-onboarding-initial-key-setup-and-registration.md):

```bash
cortexcli attest verify \\
\--image "$IMAGE\_DIGEST" \\
\--key demo-signing.pub
```

**Result:** A valid signature reports `VERIFY_VERIFIED`. An unattached signature reports `VERIFY_SIGNATURE_NOT_FOUND`.

### Step 3.5: Verify the SLSA provenance attestation

Verify that the image build originates from an authorized repository and contains valid SLSA provenance metadata.

#### ❌ Option A: Tenant (UI)
**Not supported**.

#### ❌ Option B: API
Not supported. Extract attestation predicates on the deployment node using the CLI.

#### ✅ Option C: CLI
Extract and verify the attestation predicate structure:

```bash
cortexcli attest verify-attestation \\
\--image "$IMAGE\_DIGEST" \\
\--key demo-signing.pub
```
