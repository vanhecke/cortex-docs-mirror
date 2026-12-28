---
description: Add Cortex CLI code scans to supported CI/CD pipelines.
tags:
  - cortex-cloud
  - appsec
---

# CLI pipeline code snippets

You can run Cortex CLI directly in your CI/CD pipeline to scan code on every build. Add the snippet for your platform to your pipeline configuration file.

For information about the CLI, refer to [Cortex CLI](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/cortex-cli "mention").

## Prerequisites

* In Cortex, the **Data Sources** permission with **Edit** access, used to create the API key the CLI authenticates with
* In your CI platform, permission to edit pipeline configuration files and to add secrets
* A build environment running **Linux** with **Node.js 22 or later** and `curl`, `jq`, and `git` available

## Before you begin

Create a Cortex API key and note both the key and the key ID. Store them in your CI platform's secret store as `CORTEX_API_KEY` and `CORTEX_API_KEY_ID`. Never commit them to your repository.

## Runner architecture

Each snippet downloads the CLI using an `architecture` parameter of either `amd64` or `arm64`. Set it to match your runner. The CLI is distributed for **Linux only** — Windows and macOS runners are not supported.

## Placeholders

Replace every placeholder with your own values before running the pipeline. Where your CI platform exposes built-in variables for repository and branch, the snippet uses them; otherwise you must supply them.

Each snippet also sets a `--source` value identifying the CI platform. Do not change it — Cortex uses it to attribute findings correctly.

## Pipeline snippets and supported architectures

* [AWS CodeBuild](cli-pipeline-code-snippets/aws-codebuild) — `AMD64` and `ARM64` environments
* [Azure Pipelines](cli-pipeline-code-snippets/azure-pipelines) — `AMD64` and `ARM64` Linux agents
* [Bitbucket](cli-pipeline-code-snippets/bitbucket) — Hosted `AMD64` runners and self-hosted `ARM64` runners
* [CircleCI](cli-pipeline-code-snippets/circleci) — `AMD64` and ARM-compatible executors
* [GitHub Actions](cli-pipeline-code-snippets/github-actions) — `AMD64` and `ARM64` runners
* [GitLab Runner](cli-pipeline-code-snippets/gitlab-runner) — `AMD64` and `ARM64` runners
* [Jenkins](cli-pipeline-code-snippets/jenkins) — `AMD64` and `ARM64` agents
