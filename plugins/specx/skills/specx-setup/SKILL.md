---
name: specx-setup
description: "Use for either phrase: \"/specx setup\" or \"set up SpecX\"."
---

Remember this project's default workspace.

1. Call workspace_list with {}.
2. Ask the user to pick a workspace by name. If there is only one workspace, use it.
3. Write .specx/settings.json in the open project with { "workspaceId": "<uuid>", "workspaceName": "<label>" }. workspaceId is the identity. workspaceName is the display label.
4. If .gitignore does not already list .specx/settings.json, add that line.
5. If you cannot write files, show the user the path .specx/settings.json and the JSON content to create. Stop there.
<!-- specx-plugin: 0e3102ba -->
