# Using Docker

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Developing > Using Docker
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/developing/using-docker
Products: cortex-xsiam
Summary: Cortex XSIAM guidance for running integrations and scripts with Docker.
Docker packages application dependencies into an image. It lets you run Python scripts and integrations in a controlled environment, isolated from the server. Images include the required libraries, so you do not need to run `pip install` for an integration. See the [Docker documentation](https://docs.docker.com/) for details.

### Configure Docker for Cortex XSIAM scripts and integrations

When creating a script in the Cortex XSIAM IDE, specify the Docker image in the script settings. If you do not specify an image, Cortex XSIAM uses the default Python 3.9 image.

The script or integration YAML file stores the selected image under `dockerimage`. See [Integration metadata YAML file](../components/integration-metadata-yaml-file.md).

### Automatically update Docker images with pull requests

Integrations and scripts that use `demisto/python` or `demisto/python3` update automatically when a newer tag is available. A recurring job opens a pull request in the content repository to update the image. The Pack is then distributed through Marketplace.

### Enable or disable Docker image updates

If an integration or script does not use `demisto/python` or `demisto/python3`, enable automatic updates by adding `autoUpdateDockerImage` to its YAML file. The following example enables updates for `MyIntegration`:

```yaml
commonfields:
  id: MyIntegration
  version: -1
name: MyIntegration
display: MyIntegration
script:
 dockerimage: demisto/oauthlib:1.0.0.16907
autoUpdateDockerImage: true
```

If an integration or script uses `demisto/python` or `demisto/python3` and should not update automatically, set `autoUpdateDockerImage` to `false`.

```yaml
autoUpdateDockerImage: false
```

### Docker images

Palo Alto Networks maintains Docker images in the [Demisto Docker Hub organization](https://hub.docker.com/u/demisto/). The [Dockerfiles repository](https://github.com/demisto/dockerfiles) manages image creation.

Before creating an image, check whether one already exists. Search the nightly updated [used packages list](https://github.com/demisto/dockerfiles-info/blob/master/used_packages.csv) for image metadata and installed `os/python` packages. To create a custom image for an integration or script, follow [Contributing](https://github.com/demisto/dockerfiles?tab=readme-ov-file#contributing).

> **Warning:** **Important**
>
> **Warning:** For security reasons, only images in the Palo Alto Networks Docker Hub organization are accepted.

### Docker package requirements

Before using a package in an integration, consider:

* Does the package have known security issues?
* Is the package licensed? If so, what type of license is being used?

Evaluate every package carefully, including its exact name. For example, [PyPI scans](https://bertusk.medium.com/detecting-cyber-attacks-in-the-python-package-index-pypi-61ab2b585c67) identified 11 malicious typo-squatted packages.

### Docker image licensing

The Cortex XSIAM content repository uses the MIT (Massachusetts Institute of Technology) license. Use packages with licenses compatible with MIT. As a rule, use only `permissive` licenses. For a complete list of open-source software (OSS) license types, see [Comparison of free and open-source software licenses](https://en.wikipedia.org/wiki/Comparison_of_free_and_open-source_software_licenses).

> **Note:** Other licenses may be permitted with specific approval.

### Add Dockerfiles to the Dockerfiles repository

For most public integrations, add Dockerfiles to the [`dockerfiles` repository](https://github.com/demisto/dockerfiles). After approval, the image is added to the Palo Alto Networks Docker Hub organization. See the [repository README](https://github.com/demisto/dockerfiles/blob/master/README.md) for details.
