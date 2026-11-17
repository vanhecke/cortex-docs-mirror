---
description: Cortex XSIAM guidance for README files for content entities.
tags:
  - cortex-xsiam
---

# README files for content entities

Documentation helps customers understand how to use an integration, script, or playbook. It supports tasks from creating custom playbooks to troubleshooting problems. Document each content entity in a `README.md` file. Customers can access these files in the Cortex XSIAM Developer Hub [reference docs](https://xsoar.pan.dev/docs/reference/index).

Review the [HelloWorld integration README file](https://github.com/demisto/content/blob/master/Packs/HelloWorld/Integrations/HelloWorld/README.md) when you create README files for content entities.

{% hint style="info" %}
[Images](images-in-documentation) and [videos](videos-in-documentation) can be added to documentation.
{% endhint %}

### Generate README documentation for content entities

Generate README documentation in these situations:

* The content entity is new.
* The content entity exists but has no documentation.
* The content entity changed, such as when you add a command or change context data.

### Content entity README examples

* [Azure Sentinel](https://github.com/demisto/content/blob/master/Packs/AzureSentinel/Integrations/AzureSentinel/README.md): Shows command and example formatting.
* [Slack v2](https://github.com/demisto/content/blob/master/Packs/Slack/Integrations/Slack/README.md): Includes a troubleshooting section.
* [Get Email From Email Gateway - Mimecast](https://github.com/demisto/content/blob/master/Packs/Mimecast/Playbooks/playbook-Get_Email_From_Email_Gateway_-_Mimecast_README.md): Includes an embedded playbook image.
* [JSON Feed](https://github.com/demisto/content/blob/master/Packs/FeedJSON/Integrations/FeedJSON/README.md): Embeds a video.
* [CentrifyVault](https://github.com/demisto/content/blob/master/Packs/CentrifyVault/Integrations/CentrifyVault/README.md): Embeds a YouTube video.

### Publish content entity README documentation

After a pull request (PR) containing a documentation README file is merged into `master`, it appears in the Developer Hub [reference docs](https://xsoar.pan.dev/docs/reference/index). The site updates daily. Before merging to `master`, preview the documentation locally with the `content-docs` project or create a PR in the [content-docs repository](https://github.com/demisto/content-docs).

### Preview content entity reference docs locally

Clone or download the [content-docs repository](https://github.com/demisto/content-docs). Follow the project [README](https://github.com/demisto/content-docs/blob/master/README.md) to run the site locally and generate reference docs from your local content repository. For example, run the following command from the `content-docs` checkout directory:

```programlisting
CONTENT_REPO_DIR=~/dev/demisto/content npm run reference-docs && npm start
```

### Preview reference docs with a content-docs pull request

Create a PR in the [content-docs repository](https://github.com/demisto/content-docs) with the same branch name as the related [content repository](https://github.com/demisto/content-docs) PR. State that the PR relates to the content repository PR. The `content-docs` PR includes a preview link from `deploy/netlify` in **GitHub Checks**. To create a new preview, make a whitespace-only change that triggers another build.

![](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-0d9bb9ccc725ab7069e3325702c525eac7011ec0%2Fc4d2d6fce2e390a047caac64d479705a45fa2a5b0d9cba22b82ccb1f911f1726.png?alt=media)

### Use MDX in content entity README files

Use [MDX](https://mdxjs.com/) to generate Markdown. MDX extends standard Markdown and requires HTML in the document to be JSX-compliant. Close every HTML tag. For example, use `<br/>`, not `<br>`.

Encode `<` and `>` outside code blocks as `&lt;` and `&gt;`. The build validates `README.md` files for MDX compliance.
