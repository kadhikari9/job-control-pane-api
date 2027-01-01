# Frontend

The page in the browser, built with React, TypeScript and Vite. There's no code here yet. Group 11 of the tasks in [`show-jobs-and-runs`](../openspec/changes/show-jobs-and-runs/tasks.md) creates the project.

It becomes one HTML file inside the server, so nobody has to install it separately. [LLD §16.5](../docs/low-level-design.md#165-the-ui-during-an-upgrade) says why.

- **What it has to do:** the [`ui` spec](../openspec/changes/show-jobs-and-runs/specs/ui/spec.md)
- **Where its data comes from:** [`management-api.yaml`](../contracts/openapi/management-api.yaml)
- **What it will look like in the finished product:** [HLD §12](../docs/architecture.md#12-user-interface)
