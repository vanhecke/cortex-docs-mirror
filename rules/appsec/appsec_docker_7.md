# Base image uses a latest version tag misconfiguration detected in code
RuleID: APPSEC_DOCKER_7
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-docker-7

## Impact

When possible, it is recommended to pin the version for the base image in your Dockerfiles. There are a number of potential issues that may be caused when using the latest tag. Since latest is the default tag when a tag is not specified, it does not automatically refer to the latest version of the image. This can lead to the use of outdated images and in the case of production deployments, using a dynamic version can cause unexpected behavior and difficulty in determining which version is being currently used. It is best practice to be specific as possible about what is running to make operations predictable and reliable

## How to Fix

- FROM alpine:latest
