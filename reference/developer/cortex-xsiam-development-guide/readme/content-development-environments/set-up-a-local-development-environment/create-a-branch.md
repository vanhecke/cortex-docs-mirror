# Create a branch
> Create a Git branch for your Cortex XSIAM integration before submitting a pull request.
Applies to: XSIAM
src: cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments/set-up-a-local-development-environment/create-a-branch

The Git flow requires creating a branch with your new code that you will later use to submit a Pull Request.

To create a branch, use the `git checkout -b [branch_name]` command, where the `[branch_name]` corresponds to your integration.

```shell
(venv) sb@dddd:~/demisto/content$ git checkout -b my_integration_name
Switched to a new branch 'my_integration_name'
```
