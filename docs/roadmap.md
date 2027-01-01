# Roadmap

Jobplane is built in 14 changes. After the last one, there's a first release. Each change is a folder in [`openspec/changes/`](../openspec/changes/), and adds something that people can use.

| # | Change | What it adds |
|---|---|---|
| 1 | `show-jobs-and-runs` | A page with the `@Scheduled` jobs of Spring Boot apps and their runs |
| 2 | `add-sign-in` | People sign in, roles decide who may do what, and tokens can be revoked |
| 3 | `add-audit-trail` | A record of who changed what, and signing someone out everywhere |
| 4 | `alert-on-failed-runs` | Alerts for runs that fail or take too long |
| 5 | `send-alert-messages` | Alerts arrive in Slack, in Discord, by email or through a webhook |
| 6 | `alert-on-missed-runs` | An alert when a job was due but didn't run |
| 7 | `notice-crashed-apps` | Every running copy of an app, and an alert when all of them have gone silent |
| 8 | `control-jobs` | Pause a job, or run it now |
| 9 | `detect-double-runs` | An alert when two copies do the same work, and a warning before it happens |
| 10 | `complete-run-history` | Job logs, charts and filters. Old data gets deleted |
| 11 | `connect-quartz` | Quartz jobs, and changing the schedule of a job |
| 12 | `connect-kubernetes` | Kubernetes CronJobs |
| 13 | `connect-scripts` | Check-ins with `curl`, and scripts that use the API |
| 14 | `prepare-first-release` | Container images, Helm charts, upgrades and load tests |

What's planned for after that is in the [high-level design, §14](architecture.md#14-deferred-to-later-releases).

## How it works

- **One after the other.** They're built and archived in this order, because most of them change something that an earlier one has added.
- **The specs come first, the design last.** Changes 1 and 2 are planned completely. From the third one on, a change starts with its proposal and its specs, which say what Jobplane will do. Its design and its tasks are written right before it's built, because they depend on how the earlier ones have turned out.
- **Specs can still change.** If building a change shows that a later one is wrong, correct the later one in the same pull request.
- **A later change repeats what it changes.** Where it changes a requirement, its specs have the whole text, as it will be after that. So if an earlier change gets another scenario, add it there too. Otherwise it would be lost when the later change is archived.
