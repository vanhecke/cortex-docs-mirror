# Docker From alias is not unique for multistage builds misconfiguration detected in code
RuleID: APPSEC_DOCKER_11
Sev: LOW
Cat: Compute
Subcat: Startup Script Leaks
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-docker-11

## Impact

This rule detects whether each FROM instruction in a Dockerfile uses a unique alias when building multistage images. Aliases help to identify stages, making Dockerfiles more readable and maintainable. Enforcing unique aliases ensures clarity, prevents conflicts and avoids any unintentional overwriting of stages.

## How to Fix

To mitigate this issue, ensure that each FROM instruction in your multistage Dockerfile uses a unique alias. Example: FROM node:14 as builder ... - FROM node:14 as builder # Duplicate alias + FROM node:14 as builder_2 # Unique alias ...
