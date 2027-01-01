# Backend

The server and the connectors, as Maven modules. There's no code here yet. The first group of tasks in [`show-jobs-and-runs`](../openspec/changes/show-jobs-and-runs/tasks.md) creates the project.

| Module | Java | What it is | When |
|---|---|---|---|
| `jobplane-protocol` | 11 | The messages between connectors and the server | First change |
| `jobplane-server` | 25 | The server. The page from [`frontend/`](../frontend/) becomes a part of it | First change |
| `jobplane-connector-core` | 11 | What every Java connector does, for example during an outage | First change |
| `jobplane-spring-boot-starter` | 11 | The connector for Spring Boot apps | First change |
| `jobplane-agent-kubernetes` | 25 | The connector for Kubernetes CronJobs | Later |

Which module may use what is in [LLD §2](../docs/low-level-design.md#2-maven-modules-and-dependencies). How the server is divided inside is in [LLD §3](../docs/low-level-design.md#3-server-package-structure).
