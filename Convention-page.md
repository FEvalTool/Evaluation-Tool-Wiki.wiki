# Project Github convention page

This page provides guidance on how to effectively create a PR, issue, branch, commit, project, and wiki. Additionally, it serves as a useful template for developing your own wiki documentation.

Ref: [Markdown wiki template](https://github.com/vsudakov/markdown-wiki-template/blob/main/.markdown-wiki-template/markdown-wiki-template.md#prerequisites)

**Table of content:**

- [Commit convention](#commit-convention)
- [Branch name convention](#branch-name-convention)
- [PR, Issue convention](#pr-issue-convention)
- [Project convention](#project-convention)

## Commit Convention

We will write the Commit using this format:

```shell
<type>(<optional scope>): <description>
```

Where type can be one of this value:
- API relevant changes
  - **feat** Commits, that adds or remove a new feature
  - **fix** Commits, that fixes a bug
- **refactor** Commits, that rewrite/restructure your code, however does not change any API behaviour
- **perf** Commits are special refactor commits, that improve performance
- **style** Commits, that do not affect the meaning (white-space, formatting, missing semi-colons, etc)
- **test** Commits, that add missing tests or correcting existing tests
- **docs** Commits, that affect documentation only
- **build** Commits, that affect build components like build tool, ci pipeline, dependencies, project version, ...
- **ops** Commits, that affect operational components like infrastructure, deployment, backup, recovery, ...
- **chore** Miscellaneous commits e.g. modifying .gitignore

Scope is optional, which is used when we develop a specific application (For example, in Django project myproject, we have an application book, if we build something new in that application and commit it, the commit message will be "feat(book): description")

The description contains a concise description of the change.

Ref: [Conventional Commits Cheatsheet](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13)

## Branch name convention
Branch name will be follow the format:
```shell
<branch-prefix>/<issue-number:optional>-<description>
```

For branch prefix, since this is a small project, we just only use some of them, such as:
- Feature Branches: These branches are used for developing new features. Use the prefix feature/. For instance, feature/login-system.
- Bugfix Branches: These branches are used to fix bugs in the code. Use the prefix bugfix/. For example, bugfix/header-styling.
- Documentation Branches: These branches are used to write, update, or fix documentation. Use the prefix docs/. For instance, docs/api-endpoints.

For issue number, if the branch is not serve any issue, this can be ignore, else, you should write it in the format "iss{issue_number}"

For description, use a brief, descriptive format written in lowercase with hyphens

Example of the branch name: feat/iss10-create-user-view

Ref: [Naming conventions for Git Branches — a Cheatsheet](https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534)

## PR, Issue Convention
The majority of the repository focuses on defining the format for descriptions in Issues and Pull Requests located in the .github/ISSUE_TEMPLATE and .github/PULL_REQUEST_TEMPLATE directories. Here we will mention some notice when setting up new issue and PR

For issue:
- The title should be short and descriptive
- You can use label if you can, if not, leave it None (Don't create new label, use the default ones Github gives us)
- **Important** Set the project link to that issue (This can help tracking the progress of the project)

For PR:
- The title should be written in the format <pr_type>: <title>, where pr_type is the same as branch prefix, and title is the issue title (If that PR is not serve any issue, just write a short descriptive title describe what this PR does)
-  **Important** Set the project link to that PR (This can help tracking the progress of the project)

## Project convention

Write the title and the short description (This is the must, to help contributor understand the project content)