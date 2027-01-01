# Tasks

Each group is one pull request. Its first task is always the tests, and whoever writes the code doesn't change them. A test's name says which scenario it proves, for example `history / List the runs of a job / No runs yet` (`design.md`, decision 10).

Groups 9 and 10 need group 5, but not the server. So they can be built at the same time as groups 6 to 8.

## 1. Build, database and an empty server

- [ ] 1.1 Create the Maven project in `backend/` with `jobplane-protocol` (Java 11) and `jobplane-server` (Java 25, Spring Boot 4.2), the Maven wrapper and JaCoCo. Done when `./mvnw verify` passes
- [ ] 1.2 Add `compose.yaml` and `.env.example` for PostgreSQL 16, with one database for development and one for tests. Done when `docker compose up -d --wait` succeeds, and when it stops with a clear message if the password is missing
- [ ] 1.3 Add the migration with the seven tables from `design.md`, the time limits of LLD §10.15, and the health check of LLD §14. Done when tests show that the tables are there after a start with an empty database, and that the health check notices when the database is gone
- [ ] 1.4 Add the test for the borders between modules (LLD §3). Done when it fails as soon as a module uses an internal class of another one
- [ ] 1.5 Build and test every pull request with GitHub Actions, with PostgreSQL as a service. Done when this pull request has a green check, and when a failing test turns it red
- [ ] 1.6 Write the commands into `CLAUDE.md` and `backend/README.md`. Done when following only these lines leads to a running server

## 2. Try the riskiest part first

This group writes no code that stays. It answers the first part of point 2 in LLD §17, before anything is built on it.

- [ ] 2.1 Outside the repository, build a minimal starter that wraps `@Scheduled` jobs as in LLD §11.2, and three small apps: Spring Boot 2.7 on Java 11, 3.5 on Java 17 and 4.2 on Java 25, each with the real ShedLock. Done when the same JAR file starts in all three
- [ ] 2.2 Try in each app: two copies with one lock, in both of ShedLock's modes; a job that throws an exception; a job in a `final` class; a `private` job; a job that the app calls itself. Done when there's a result for every case and every version, and each one is compared with the same app without the starter
- [ ] 2.3 Write the results into LLD §11.2 and §17, and correct the specs and the design if something turned out differently. Done when §17 no longer asks what has been answered

## 3. Errors, and who can reach the server

Covers `shared / One form for every error`, `access / Only reachable from the same computer` and `access / Other websites can't use the server`. What needs a real endpoint is tested in groups 4 and 8.

- [ ] 3.1 Write the tests, with a small endpoint that exists only in the tests. For "from another computer", they connect to this computer's own address in the network. Done when they fail because the behaviour is missing, and for no other reason
- [ ] 3.2 Add the one error handler, and the trace ID in answers and logs (LLD §8 and §14). Done when the tests of `shared` pass
- [ ] 3.3 Listen on `127.0.0.1` only, check the host name, and add the three filter chains (`design.md`, decision 6). Done when the tests of `access` pass

## 4. Environments and tokens

Covers `catalog / Create an environment`, `access / Create a token for connectors` and `access / Connectors need a valid token`.

- [ ] 4.1 Write the tests, also for two requests at the same moment, and for another website that wants a token. Done when they fail because the endpoints are missing
- [ ] 4.2 Add the contract test (ADR-016). It compares the endpoints, parameters and fields in the code with `contracts/openapi/`, checks every request and answer of the other tests, and checks the examples. Operations that aren't built yet are on a list, and each group takes off its own. Done when renaming a field in the contract makes it fail
- [ ] 4.3 Add `createEnvironment`. Done when its tests pass
- [ ] 4.4 Add `createAgentToken` with the format of LLD §12.2, and the filter that checks tokens under `/connect/`. Done when its tests pass, and when neither the database nor the log contains the token

## 5. The connectors' messages

- [ ] 5.1 Write the tests: every message class has the same fields as its schema, and every kind of secret in LLD §12.9 is found, while ordinary texts stay as they are. Done when they fail because the classes are missing
- [ ] 5.2 Add the message classes and `Uuid7` to `jobplane-protocol`. Done when the contract test covers them, and the module has no library at runtime
- [ ] 5.3 Add the patterns that find secrets. Done when their tests pass, also for a text of 1 MB, which has to take less than a second

## 6. Registration

Covers `catalog` except for environments, the two environments in `access / A token works in one environment only`, and `ingest / Turn down what can't be used at all` for registrations.

- [ ] 6.1 Write the tests, also for two copies that start at the same moment. Done when they fail because the endpoint is missing
- [ ] 6.2 Add `registerInstance`, which reads each job on its own, so one bad job becomes a warning. Done when the tests for warnings pass
- [ ] 6.3 Save a registration in one transaction: first the service, then the instance, then the jobs. Done when all tests of this group pass

## 7. Event batches

Covers the rest of `ingest` and of `access / A token works in one environment only`.

- [ ] 7.1 Write the tests. For "the database goes away in the middle", the connection runs through a small relay in the test that stops answering. Done when they fail because the endpoint is missing
- [ ] 7.2 Add `reportEvents`, which reads each event on its own. Done when the tests for rejected events pass
- [ ] 7.3 Save a batch in one transaction (`design.md`, decision 5). Done when the tests for repeats, for the order of events and for a lost database pass
- [ ] 7.4 Remove secrets, and shorten long texts afterwards. Done when all tests of this group pass

## 8. Lists of jobs and runs

Covers `history`, `shared / Long lists come in pages`, and the scenario "The database can't be reached".

- [ ] 8.1 Write the tests. Done when they fail because the endpoints are missing
- [ ] 8.2 Add `listJobs` and `getJob`. Done when their tests pass, and when a test shows that one page needs two queries at most, however many jobs there are
- [ ] 8.3 Add `listRuns`. Done when all tests of this group pass, and the contract test has no missing operations left

## 9. Connector core

Covers `connector-core`.

- [ ] 9.1 Write the tests against a small fake server that can be slow, be away, and give any answer. Waiting times come from a clock that the tests control, so no test sleeps. Done when they fail because the module is missing
- [ ] 9.2 Read and write the messages with the built-in JSON code of LLD §11.1. Done when it reads and writes every example in `connector-api.yaml`
- [ ] 9.3 Add the buffer and the part that records runs. Done when the tests for "Never get in the app's way" pass
- [ ] 9.4 Add the HTTP client. Done when the tests for "Keep the token safe" pass
- [ ] 9.5 Add the thread that registers and sends, with the right reaction to every answer. Done when the tests for delivering, for bad answers and for what the server turns down pass
- [ ] 9.6 Remove secrets, and finish cleanly. Done when all tests of this group pass on Java 11 and 25

## 10. Spring Boot starter

Covers `spring-boot-starter`.

- [ ] 10.1 Write the tests once, add the three modules that run them (`design.md`, decision 8), and give GitHub Actions JDK 11 and 17 as well. Done when all three fail because the starter is missing
- [ ] 10.2 Add the settings and the switch that turns the starter on. Done when the tests for "Stay off until someone turns it on" pass in all three
- [ ] 10.3 Find the jobs and their schedules. Done when the tests for "Find the app's jobs" pass in all three
- [ ] 10.4 Report the runs, and leave alone what can't be seen. Done when all tests pass in all three, and when the app has no new libraries except Jobplane's own
- [ ] 10.5 Write a page in `docs/` that explains how to connect an app. Done when following it with a new, empty Spring Boot app works

## 11. The page

Covers `ui`.

- [ ] 11.1 Create the project in `frontend/`, and write the tests with data from the contract's examples. Done when they fail because the page is empty
- [ ] 11.2 Build the page into one file and let the server deliver it, with the content security policy of LLD §12.1. Done when the packaged server shows it, and the browser reports nothing that was blocked
- [ ] 11.3 Show the list of jobs, also when it's empty, loading or can't be loaded. Done when the tests for "Show all jobs" pass
- [ ] 11.4 Show a job with its runs under an address of its own. Done when the tests for "Show the runs of a job" pass
- [ ] 11.5 Keep the page up to date, also after the server was away. Done when the tests for "Keep itself up to date" pass
- [ ] 11.6 Make it work without a mouse and without colours. Done when the tests for this pass, and an automatic accessibility check finds nothing

## 12. From the app to the page

- [ ] 12.1 Add a demo app with an ordinary job, a long one, one that fails with a password in its message, and one in a `final` class. Done when it starts with one command and shows up on the page
- [ ] 12.2 Test the whole path with the real server, PostgreSQL, the demo app and a browser. For the flows "Registration and discovery" and "Run reporting" of LLD §15, test the normal case and these failures: the server is away for a while, the database is away for a while, and the app is stopped during a run. Done when the tests pass three times in a row
- [ ] 12.3 Add a script that lists the scenarios no test names. Done when it finds none for this change, and when GitHub Actions runs it for `openspec/specs/`
- [ ] 12.4 Write a `README.md` for the repository: what Jobplane does today, what it can't do yet, and how to try it. Done when someone who has never seen it gets to the page with it

## Workflow follow-up

- Let an agent that hasn't seen the work compare it with the specs, and fix what it finds.
- Compare `docs/` and `contracts/openapi/` with what was built, and correct them if needed.
- Archive the change with `openspec archive show-jobs-and-runs`. This moves the requirements into `openspec/specs/`.
- Start the next change, `add-sign-in`.
