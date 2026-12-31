# Reference C: Bitbucket Data Center events
> Events Cortex Cloud subscribes to for Bitbucket Data Center.
Applies to: APPSEC
src: application-security/application-security/onboard-data-sources/onboard-version-control-systems/bitbucket-data-center/reference-c-bitbucket-data-center-events

## Reference C: Bitbucket Data Center events

Cortex Cloud subscribes to the following Bitbucket Data Center events.

**Repository and pull request events**

* **pr:merged**: A pull request is merged.
* **pr:updated**: A pull request's reviewer list changes.
* **pr:opened**: A pull request is opened.
* **repo:added**: A comment is added to a repository.
* **repo:forked**: A repository is forked.
* **repo:refs\_changed**: Repository references change.
* **repo:edited**: A repository comment is edited.
* **pr:declined**: A pull request is declined.
* **pr:deleted**: A pull request or pull request comment is deleted.
* **repo:deleted**: A repository comment is deleted.
* **pr:edited**: A pull request is edited.
* **pr:unapproved**: A reviewer unapproves a pull request.
* **pr:modified**: A pull request is modified.
* **mirror:repo\_synchronized**: A mirrored repository synchronizes.
* **pr:needs\_work**: A reviewer requests changes.
* **pr:approved**: A reviewer approves a pull request.
* **repo:modified**: A repository is modified.
* **pr:added**: A comment is added to a pull request.

### CI/CD module events

Cortex Cloud subscribes to these additional events for the CI/CD module.

**CI/CD events**

* **Project**: `proj:modified`
* **Repository**: `repo:refs_changed`, `repo:forked`, `repomodified`, `repoadded`, `repoedited`, `repodeleted`
* **Pull request**: `pr:opened`, `pr:from_ref_updated`, `pr:to_ref_updated`, `pr:modified`, `prupdated`, `prapproved`, `prunapproved`, `prneeds`, `pr:merged`, `pr:declined`, `pr:deleted`, `pradded`, `predited`, `prdeleted`
