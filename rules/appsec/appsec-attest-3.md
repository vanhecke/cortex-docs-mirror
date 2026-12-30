# Image signature verification failed due to untrusted public key in pipeline

ID: appsec/appsec-attest-3
Severity: High
Tags: cortex-cloud, appsec

The cortex-cli attest verify command run in the pipeline (pre-deploy gate) detected an artifact signed by a signing key NOT in the customer's Trusted Public Keys. Deployment should not proceed.
