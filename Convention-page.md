# Wiki convention page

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


### `.images` directory

Keep all images in `.images` directory of the project root. This allows moving markdown documents across any subdirectories without the need to update links to images.

Regardless of where the markdown page is placed within the repository, all image links are related to the project root as below:

```markdown
![img](/.images/sample-image.png)
```

![img](/.images/sample-image.png)

### `pre-commit` hook

`pre-commit` hook automatically detects the image files that are not referenced anywhere within the repository anymore and removes them.

To enable this `pre-commit` hook - run the following command within the project root directory:

```shell
chmod 755 .images/untrack-unused-images.sh; \
ln --symbolic ../../.images/untrack-unused-images.sh .git/hooks/pre-commit
```

## markdownlint

- usage of style checker ([like this](https://github.com/DavidAnson/markdownlint)) which detects styling issues - is highly-appreciated

## VS Code

For [VS Code](https://code.visualstudio.com/) plenty of settings and extensions are available to simplify work with Markdown. The below is the list of the selected settings/extensions.

EXTENSIONS ARE NOT INSTALLED AUTOMATICALLY - each extension needs to be installed individually. But the configuration for each extension is applied automatically.

Proposed VS Code **workspace** settings are located in [/.vscode/settings.json](/.vscode/settings.json). These settings include both vs-code-internal and extenstion-specific settings.

You may remove [/.vscode/](/.vscode/) directory if you don't use VS Code.

### VS Code internal settings

- auto-save files [/.vscode/settings.json#L9-L10](/.vscode/settings.json#L9-L10)
- render new-lines on Markdown Preview (as github does) [/.vscode/settings.json#L12-L13](/.vscode/settings.json#L12-L13)

### "Paste Image" extenstion

home page: [https://marketplace.visualstudio.com/items?itemName=mushan.vscode-paste-image](https://marketplace.visualstudio.com/items?itemName=mushan.vscode-paste-image)

installation from command palette (`Ctrl + P`): `ext install mushan.vscode-paste-image`

allows pasting images from the clipboard directly into Markdown document by pressing `Ctrl + Alt + V` (by default).

Every image is automatically saved in `/.images/` directory using an automatically-generated name and the project-root-related-link to that is pasted in the current markdown document.

Preferences for this extension: [/.vscode/settings.json#L17-L31](/.vscode/settings.json#L17-L31)

### "Markdown All in One" extension

home page: [https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)

installation from command palette (`Ctrl + P`): `ext install yzhang.markdown-all-in-one`

among those numerous features what this extension provides - there is one extra useful to generate/update a table of content.

Preferences for this extension: [/.vscode/settings.json#L35-L40](/.vscode/settings.json#L35-L40)

### "markdownlint" extension

home page: [https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)

installation from command palette (`Ctrl + P`): `ext install DavidAnson.vscode-markdownlint`

aforementioned [markdownlint style checker](#markdownlint) is available as [a plugin for VS Code](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint).