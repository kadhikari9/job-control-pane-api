# Tasks

This change starts when `show-jobs-and-runs` is built and archived.

Each group is one pull request. Its first task is always the tests, and whoever writes the code doesn't change them. A test's name says which scenario it proves, for example `access / A sign-in ends / Signing out`.

The groups for the page (5, 10 and 12) get their data from the contract's examples. So they can be built at the same time as the groups for the server, and are merged after them. Group 13 is never merged before group 7, because it opens the server to other computers.

## 1. The contract

- [ ] 1.1 Add the eight operations of `design.md`, decision 2, to `management-api.yaml`, with an example for every request and answer, the errors `401` and `403`, and the cookie of someone who's signed in. Put them on the contract test's list of operations that aren't built yet. Done when the contract test passes, and when it fails as soon as one of them is taken off this list
- [ ] 1.2 Add `401` and `403` to the older operations, and describe how people sign in instead of saying that nobody can. Done when `contracts/openapi/` no longer says that there's no sign-in

## 2. An identity provider on your own computer

- [ ] 2.1 Write a test that asks the provider for its settings, and for its sign-in page with Jobplane's client ID. Done when it fails because nobody answers
- [ ] 2.2 Add Keycloak to `compose.yaml`, with the realm, the three people and the health check (`design.md`, decision 9). Done when `docker compose up -d --wait` succeeds and the test passes, and when it stops with a clear message if the password or the secret is missing in `.env`
- [ ] 2.3 Start Keycloak in GitHub Actions as well. Done when the test passes there
- [ ] 2.4 Add the commands to `CLAUDE.md` and `backend/README.md`. Done when following only these lines leads to a page where all three people can sign in

## 3. Sign in and out, on the server

Covers `access / Sign in with an account of the organization`, `access / A sign-in ends`, and the scenario "Another website wants to sign someone out". "Not signed in" follows in group 7.

- [ ] 3.1 Write the tests. One of them signs in and out at the real Keycloak, and the others use Spring Security's test support. Done when they fail because the addresses are missing
- [ ] 3.2 Add the migration for sign-ins and Spring Session, also for sign-ins that can't be read any more, and for a lost database (`design.md`, decision 4). Done when the tests for these two and for a restart pass
- [ ] 3.3 Add signing in and `getMe`. Done when the tests for signing in pass, and when a test finds no email address, no token and no code in everything that the others have logged
- [ ] 3.4 Add `signOut` and the limit of 8 hours. Until group 7, only `signOut` needs the CSRF header. Done when all tests of this group pass, and the older ones without a change

## 4. When the provider doesn't answer

Covers `access / Only new sign-ins need the identity provider`.

- [ ] 4.1 Write the tests, with a small server in the test that hangs, refuses connections, and comes back. Done when they fail because people wait too long, or see an error that doesn't help them
- [ ] 4.2 Load the provider's settings without a lock and with time limits, and once in the background after the start (`design.md`, decision 7). Done when the tests for the start and for several people at once pass
- [ ] 4.3 Give the other three calls time limits too, and tell an outage from other failures. Done when all tests of this group pass, and when one shows for each of the four calls that it ends after 7 seconds at the latest

## 5. Sign in and out, on the page

Covers `ui / Sign in and come back`, `ui / Say why signing in didn't work` and `ui / Show who's signed in`.

- [ ] 5.1 Let the older tests of the page, and the one of the whole path, start with someone who's signed in, and change nothing else in them. Then write the new ones. Done when the older ones pass, and the new ones fail because the page doesn't ask who's there
- [ ] 5.2 Start a sign-in when it's needed, and come back to the same address (`design.md`, decision 8). Done when the tests for this pass, also the one against an endless loop
- [ ] 5.3 Add the pages `/sign-in-failed` and `/signed-out`. Done when the tests for failed sign-ins pass
- [ ] 5.4 Show who's signed in, and let them sign out. Done when all tests of this group pass, the one for the "back" button in a real browser
- [ ] 5.5 Let Vite pass the server's addresses on. Done when signing in works on the page that Vite delivers, and `frontend/README.md` says how

## 6. Roles

Covers `access / The first admins come from the settings`.

- [ ] 6.1 Write the tests, also for roles from groups, in one environment, in all of them, and for several at once. Done when they fail because `getMe` has no roles
- [ ] 6.2 Add the migration for roles, and the query of `design.md`, decision 5. Done when the tests for roles from the database pass
- [ ] 6.3 Add the admins from the settings. Done when all tests of this group pass

## 7. Everyone has to sign in

Covers `access / Roles decide who may do what`, `access / Every operation says who may use it`, `catalog / Create an environment`, `shared / One form for every error`, and the scenarios "Not signed in" and "Another website wants a token".

- [ ] 7.1 Let every older test that uses the management API sign in first, with one helper, and change nothing else in them. Done when they all still pass
- [ ] 7.2 Write the new tests, also the one that calls every operation as five different people (LLD §12.3). Done when they fail because everyone gets in
- [ ] 7.3 Add a rule at every operation, and the check at the start that finds a missing one. Done when the tests for roles pass, and when the server doesn't start with an operation that has no rule
- [ ] 7.4 Answer `401` to everyone who isn't signed in, and ask for the CSRF header with every change. Done when all tests of this group pass
- [ ] 7.5 Change `README.md`: whoever tries it out signs in, and creates an environment and a token in the browser's console until group 10. Done when following it leads to a job on the page

## 8. Everyone sees only their environments

Covers `history / List all jobs with their latest run`, `history / List the runs of a job` and `catalog / List environments`.

- [ ] 8.1 Write the tests, with people who have a role in only one of two environments. Done when they fail because these people see too much
- [ ] 8.2 Filter jobs, runs and totals in the query. Done when their tests pass, and when one shows that a page of the list needs only one query more than before, the one for the roles
- [ ] 8.3 Add `listEnvironments`. Done when all tests of this group pass

## 9. Tokens end, and can be revoked

Covers `access / Create a token for connectors`, `access / Connectors need a valid token` and `access / List and revoke tokens`.

- [ ] 9.1 Add `expiresAt` to `createAgentToken` in the contract, and write the tests. Done when they fail because tokens never end
- [ ] 9.2 Add the migration for tokens, and keep who created one, when, and its end. Done when the tests for creating one pass
- [ ] 9.3 Turn down tokens that have run out or were revoked, and keep when one was last used. Done when their tests pass, and when one shows that ten requests in a minute lead to a single write
- [ ] 9.4 Add `listAgentTokens` and `revokeAgentToken`. Done when all tests of this group pass

## 10. Environments and tokens, on the page

Covers `ui / Set up environments in the browser`, `ui / Create and revoke tokens in the browser` and `ui / Show all jobs`.

- [ ] 10.1 Write the tests. Done when they fail because the pages are missing
- [ ] 10.2 Add the page for environments, with links to it only for admins. Done when the tests for environments pass
- [ ] 10.3 Add the page for tokens. Done when its tests pass, and when the whole token is nowhere in the page any more after the admin has left it
- [ ] 10.4 Lead admins to these pages while there are no jobs. Done when all tests of this group pass, and an automatic accessibility check finds nothing on the new pages
- [ ] 10.5 Replace the browser's console in `README.md`, and the requests by hand in the page about connecting an app. Done when following either of them works with the page alone

## 11. Give and take away roles, on the server

Covers `access / Give a role` and `access / List and take away roles`.

- [ ] 11.1 Write the tests, also for two admins who give the same role at the same moment. Done when they fail because the operations are missing
- [ ] 11.2 Add `createRoleBinding` and `deleteRoleBinding`. Done when their tests pass
- [ ] 11.3 Add `listRoleBindings`, with the admins from the settings first. Done when all tests of this group pass, also with a list that needs two pages, and when the contract test has no missing operations left

## 12. Roles, on the page

Covers `ui / Give and take away roles in the browser` and `ui / Help someone without a role`.

- [ ] 12.1 Write the tests, also for an admin of only one environment. Done when they fail because the pages are missing
- [ ] 12.2 Add the page for roles. Done when its tests pass
- [ ] 12.3 Add what someone without a role sees. Done when all tests of this group pass, and an automatic accessibility check finds nothing on the new pages

## 13. Other computers

Covers `access / Encrypted, or only on the same computer` and the scenario "Another website pretends to be this server". `access / Only reachable from the same computer` goes away.

- [ ] 13.1 Write the tests, and take out the ones of the requirement that goes away. For "For a team", a small program in the test does the encryption, with a certificate that the test makes itself. Done when they fail because the setting is missing
- [ ] 13.2 Add `public-url`, its rules, and the address that the server listens on (`design.md`, decision 6). Done when the tests for all kinds of addresses pass
- [ ] 13.3 Let cookies and redirects follow from this address, and ignore what a request says about it. Done when all tests of this group pass, also one with an invented `X-Forwarded-Host`
- [ ] 13.4 Write a page in `docs/` about setting up Jobplane for a team: what to enter at the identity provider, which claims it has to send, what to know about Entra ID, HTTPS, the settings, and what to limit in front of the server. Done when someone who follows it with a Keycloak of their own is signed in on another computer

## 14. From a new server to the first job

- [ ] 14.1 Test the whole path with the real server, PostgreSQL, Keycloak, the demo app and a browser. An admin signs in, creates an environment and a token, connects the app, and gives a viewer a role. The viewer sees the job, and can't change anything. Also test these failures: someone has no role, a token is revoked while the app is running, and the provider is away. Done when the tests pass three times in a row in Chromium, Firefox and WebKit
- [ ] 14.2 Run the script that lists scenarios without a test. Done when it finds none for this change

## Workflow follow-up

- Let an agent that hasn't seen the work compare it with the specs, and fix what it finds. This change decides who gets in, so let another one look only for ways around it.
- Compare `docs/` and `contracts/openapi/` with what was built, and correct them if needed.
- Archive the change with `openspec archive add-sign-in`. This moves the requirements into `openspec/specs/`.
- Start the next change, `add-audit-trail`.
