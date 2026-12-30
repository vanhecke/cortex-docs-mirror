# Docker From alias is not unique for multistage builds misconfiguration detected in code

ID: appsec/appsec_docker_11
Severity: Low
Tags: cortex-cloud, appsec

This rule detects whether each FROM instruction in a Dockerfile uses a unique alias when building multistage images. Aliases help to identify stages, making Dockerfiles more readable and maintainable. Enforcing unique aliases ensures clarity, prevents conflicts and avoids any unintentional overwriting of stages.

## Response

To mitigate this issue, ensure that each FROM instruction in your multistage Dockerfile uses a unique alias. Example: FROM node:14 as builder ... - FROM node:14 as builder # Duplicate alias + FROM node:14 as builder_2 # Unique alias ...
