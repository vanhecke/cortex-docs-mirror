---
description: Sign container image digests during builds and verify them before deployment.
tags:
  - cortex-cloud
  - appsec
---

# Step 3: Build-time signing and verification (CI/CD pipeline execution)

Cryptographically sign container image digests during pipeline builds and verify them before deployment.

**Frequency:** Runs automatically on every code push or release build.

### Step 3.1: Configure pipeline secrets

Store the private key generated during onboarding (Step 1.1) and API credentials securely inside your CI/CD platform secret store.

{% tabs %}
{% tab title="❌ Option A: Tenant (UI)" %}
**Not supported**. Manage secrets in your CI/CD provider, such as GitHub Secrets or GitLab CI/CD Variables.
{% endtab %}

{% tab title="❌ Option B: API" %}
**Not supported**. Manage secret storage through your CI/CD platform API or vault.
{% endtab %}

{% tab title="✅ Option C: CI/CD secret vault" %}
Configure the following required environment variables in your pipeline secret manager:

* **`COSIGN_PRIVATE_KEY`:** Full contents of `demo-signing.key` from [Step 1.1](step-1-trust-onboarding-initial-key-setup-and-registration)
* **`COSIGN_PASSWORD`:** Password that encrypts the private key
* **`CORTEX_API_KEY` and `CORTEX_API_KEY_ID`:** Platform credentials from **Settings** → **Configurations** → **API Keys**
{% endtab %}
{% endtabs %}

### Step 3.2: Build and push the container image

Build the container image and push it to your container registry before attempting signature creation.

{% tabs %}
{% tab title="❌ Option A: Tenant (UI)" %}
**Not supported**. Run build and push commands on a build runner or local workstation.
{% endtab %}

{% tab title="❌ Option B: API" %}
**Not supported**. Use a container engine such as Docker, BuildKit, or Kaniko.
{% endtab %}

{% tab title="✅ Option C: CLI (Docker / Runner Build)" %}
Build and push the image. Then capture its immutable digest reference:

```bash
docker build -t "$IMAGE\_REPOSITORY:$TAG" .

docker push "$IMAGE\_REPOSITORY:$TAG"

IMAGE\_DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE\_REPOSITORY:$TAG")
```

{% hint style="danger" %}
Sign the immutable `@sha256:` digest. Do not sign mutable tags such as `:latest`.
{% endhint %}
{% endtab %}
{% endtabs %}

### Step 3.3: Sign the artifact image digest

Sign the pushed container image digest using the private key configured in **Step 3.1** and upload the signature to the registry.

{% tabs %}
{% tab title="❌ Option A: Tenant (UI)" %}
**Not supported**. Cryptographic signing requires private-key access on a build runner.
{% endtab %}

{% tab title="❌ Option B: API" %}
**Not supported**. Run signing operations on the build runner to protect the private key.
{% endtab %}

{% tab title="✅ Option C: CLI" %}
Run the signing command against the immutable digest:

```bash
COSIGN\_PASSWORD="$COSIGN\_PASSWORD" cortexcli attest sign \\
\--upload \\
\--image "$IMAGE\_DIGEST" \\
\--key /tmp/cosign.key
```

**Result:** The registry stores `.sig` signature and `.att` provenance-attestation entries next to the image digest.
{% endtab %}
{% endtabs %}

### Step 3.4: Verify cryptographic signatures

Verify that a container image digest possesses a valid signature corresponding to a public key registered in [Step 1.5: Register the public key](https://app.gitbook.com/s/8Z0RLJ1BFF5TQL8VtUeK/artifact-attestation/artifact-attestation-workflow/generate-a-publicprivate-key-pair#step-1.5-register-the-public-key).

{% tabs %}
{% tab title="❌ Option A: Tenant (UI)" %}
**Not supported**.
{% endtab %}

{% tab title="❌ Option B: API" %}
**Not supported**. Verify runtime signatures directly on deployment nodes using the CLI.
{% endtab %}

{% tab title="✅ Option C: CLI" %}
Submit the image digest and public key from [Step 1.1](step-1-trust-onboarding-initial-key-setup-and-registration):

```bash
cortexcli attest verify \\
\--image "$IMAGE\_DIGEST" \\
\--key demo-signing.pub
```

**Result:** A valid signature reports `VERIFY_VERIFIED`. An unattached signature reports `VERIFY_SIGNATURE_NOT_FOUND`.
{% endtab %}
{% endtabs %}

### Step 3.5: Verify the SLSA provenance attestation

Verify that the image build originates from an authorized repository and contains valid SLSA provenance metadata.

{% tabs %}
{% tab title="❌ Option A: Tenant (UI)" %}
**Not supported**.
{% endtab %}

{% tab title="❌ Option B: API" %}
Not supported. Extract attestation predicates on the deployment node using the CLI.
{% endtab %}

{% tab title="✅ Option C: CLI" %}
Extract and verify the attestation predicate structure:

```bash
cortexcli attest verify-attestation \\
\--image "$IMAGE\_DIGEST" \\
\--key demo-signing.pub
```
{% endtab %}
{% endtabs %}
