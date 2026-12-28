---
description: Events Cortex Cloud subscribes to for GitLab SaaS.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: Subscribed events

This reference lists the GitLab SaaS events that Cortex Cloud Application Security subscribes to.

| Category | Event                        | Description                                                                                                                           |
| -------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Projects | c                            | —                                                                                                                                     |
| —        | merge\_requests\_events      | This event is triggered when merge or pull requests are created, updated, merged, closed, or have changes made to them                |
| —        | push\_events                 | This event occurs whenever code changes are pushed to a repository, indicating new commits being added to the version control history |
| —        | tag\_push\_events            | This event is triggered when new tags are pushed to a repository                                                                      |
| —        | note\_events                 | This event is generated when comments or notes are added to various objects within GitLab, such as issues, merge requests, or commits |
| —        | confidential\_note\_events   | Similar to note\_events, but specifically for confidential comments or notes that are restricted to certain users or groups           |
| —        | issues\_events               | This event is triggered when issues are created, updated, closed, or have changes made to them                                        |
| —        | confidential\_issues\_events | Similar to issues\_events, but specifically for confidential issues that are restricted to certain users or groups                    |
| —        | job\_events                  | This event occurs when jobs defined in CI/CD pipelines are created, updated, started, finished, or have changes made to them          |
| —        | pipeline\_events             | This event is generated when pipelines are created, updated, started, finished, or have changes made to them                          |
| —        | wiki\_page\_events           | This event occurs when changes are made to wiki pages within GitLab, including creation, updates, and deletions                       |
| —        | deployment\_events           | This event is triggered when deployments are created, updated, started, finished, or have changes made to them                        |
| —        | releases\_events             | This event occurs when releases are created, updated, published, or have changes made to them                                         |
| Groups   | —                            | —                                                                                                                                     |
| —        | subgroup\_events             | This event is specific to GitLab groups and occurs when changes are made to subgroups within a group hierarchy                        |
