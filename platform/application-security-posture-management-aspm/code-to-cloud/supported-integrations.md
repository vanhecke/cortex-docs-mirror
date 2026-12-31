# Supported integrations
> Providers that Cortex Cloud requires to build Code to Cloud asset lineage.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/code-to-cloud/supported-integrations

To build the asset lineage, Cortex Cloud requires integration with specific providers across your stack.

| Component | Supported provider/build tool |
|---|---|
| VCS | GitHub, GitLab, Bitbucket, Azure DevOps |
| CI/CD | GitHub Actions, GitLab CI/CD, Azure Pipeline, Jenkins, CircleCI |
| Containers | Docker CLI → Container image, docker compose, docker buildx, Kaniko, Buildah, Podman/img |
| VM images | AWS EC2 Image Builder, Packer → AWS AMI, Packer, Azure Image Builder, GCP VM Image Builds, OCI Custom Images |
| IaC | Terraform (.tf), CloudFormation (.yml, .json) |
