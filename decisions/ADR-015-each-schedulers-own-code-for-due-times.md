# ADR-015: Each scheduler's own code works out when its jobs are due

## Status
Proposed

## Date
2026-12-28

## Context
To notice a missed run, the server has to know when the job was due. The Spring Boot starter reports the next due time itself, but not while its application is down, and the Kubernetes agent and scripts never report one. So the server also has to work it out from the cron expression.

That's harder than it looks, because every scheduler reads an expression a little differently. In the field for weekdays, `*/2` means Sunday, Tuesday, Thursday and Saturday to Kubernetes, but Sunday, Monday, Wednesday and Friday to Spring. And `2` means Monday to Quartz, but Tuesday to Spring. More differences show when the clocks change. One wrong time is a false alert, or a missed run that nobody hears about.

So far, the design used one library for all of them, cron-utils. Its last release is from March 2023, and fixes from 2024 are still waiting for the next one. It also describes every scheduler's rules a second time, so it can differ from the scheduler that really runs the job.

## Decision
- **Spring expressions:** Spring's own `CronExpression`, which the server has anyway.
- **Quartz expressions:** Quartz's own `CronExpression`. The server uses only this class of the library and never starts a Quartz scheduler. Spring Boot manages the version.
- **Five-field expressions:** a small class of our own, `UnixCronTimes`. For CronJobs, it reads an expression as Kubernetes does. For everything else, it reads it as Linux cron does.
- **One search for all of them.** Each class only says when a job is due next. `CronScheduleCalculator` finds the last due time from that. It also gets past a wrong answer around a clock change.
- **What a connector reports still comes first** (`nextFireAt`).

The rules in detail are in [LLD §10.5](../architecture/03-low-level-design.md#105-missed-runs).

## Alternatives Considered

### Keep cron-utils
- Pros: one library for every kind of expression, and nothing of our own to maintain.
- Cons: it's hardly updated any more. If the tests found a mistake, we'd have to wait for a release or publish a copy of our own.
- Rejected: false alerts are the biggest risk for Jobplane, so its due times can't depend on that.

### Spring's class for everything
- Pros: no other library, and no class of our own.
- Cons: it reads weekdays differently from Kubernetes, Linux cron and Quartz, and doesn't know Quartz's field for the year. If both day fields are set, it always wants both to match.
- Rejected: many expressions would get wrong due times, and nobody would see an error.

### A copy of Quartz's class instead of the library
- Pros: no dependency on a whole scheduler for one class.
- Cons: later fixes don't arrive by themselves.
- Rejected: Spring Boot keeps the library up to date, and the rest of it does no harm.

### A class of our own for all of them
- Pros: one way of doing it, and no library at all.
- Cons: Spring and Quartz also know rules such as the last weekday of a month or the third Friday. We'd have to copy every detail of them.
- Rejected: their code runs the job, so it's right by definition.

## Consequences
- A mistake in Spring's or Quartz's class is in the application too. So the server still expects what really happens, as long as both use a similar version.
- `UnixCronTimes` has about 150 lines. A mistake in it is ours to fix, without waiting for anyone.
- The server brings Quartz along for one class. The security scan watches it like any other library.
- Another dialect needs a `CronTimes` of its own, and a new version of the server.
- On Lord Howe Island in Australia, the clocks change by only 30 minutes. Kubernetes' library then skips some runs, for example a daily one at midnight. Jobplane reports them as missed, because they are.
- A prototype has tried this with Spring's real class:
  - `UnixCronTimes` passes all 85 cases of robfig/cron's own tests that have no seconds. That's the library in Kubernetes.
  - It agrees with a check of every single minute, for 26 months and 240 combinations of expression, time zone and reading.
  - It agrees with a copy of robfig/cron's algorithm in every time zone that Java knows, except on Lord Howe Island.
  - Over two simulated years, 524 jobs that ran on time raised no alert. For 3,106 jobs that left out one run, each missing run was noticed exactly once.
- The prototype didn't include Quartz's class or the real robfig/cron. Both belong to the tests ([LLD §15](../architecture/03-low-level-design.md#15-testing-strategy)).
