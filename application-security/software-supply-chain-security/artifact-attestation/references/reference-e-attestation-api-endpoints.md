---
description: API endpoints for managing attestation public keys and signing pipelines.
tags:
  - cortex-cloud
  - appsec
---

# Reference E: Attestation API endpoints

This Attestation API manages the public keys used to verify signed CI/CD artifacts (cosign attestations), and lets you ask which pipelines perform artifact signing and which keys verify a given pipeline.

Two groups of endpoints:

* Public-key management (1–7) — register, list, read, update, delete keys, and validate a key before registering it.
* Pipeline queries (8–9) — read-only lookups over pipeline signing data.

For authorization and complete request/response guidelines, refer to [ASPM, CI/CD, and Application Security Overview](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/application-security-overview).

### Endpoint summary

All paths are relative to `/public_api/appsec/v1/attestation`.

| Method | Endpoint                            | Purpose                                                                                                                                   |
| ------ | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| POST   | `/public-key/add`                   | Registers a new public key under a name and rotation interval, so that signatures made with the matching private key can be verified.     |
| GET    | `/public-key/is-key-exist`          | Checks whether a key with the given name is already registered.                                                                           |
| GET    | `/public-key/list`                  | Lists all registered keys with their name, fingerprint, rotation schedule and status. It doesn't return the key material.                 |
| GET    | `/public-key/get`                   | Returns one registered key, including the public key material itself.                                                                     |
| POST   | `/public-key/update`                | Replaces the public key, changes the rotation interval, or both, for an existing key.                                                     |
| DELETE | `/public-key/delete`                | <p>Removes a registered key.</p><p><br></p>                                                                                               |
| POST   | `/public-key/is-key-type-supported` | Checks whether a public key's type is supported before you register it. It doesn't register the key.                                      |
| POST   | `/pipelines-with-signing`           | Lists the CI/CD pipelines where artifact signing has been detected. Results come back in pages.                                           |
| POST   | `/verify-keys-for-pipeline`         | For one or more pipelines, given by asset ID or part of the name, returns which registered keys match the signing key each pipeline uses. |
