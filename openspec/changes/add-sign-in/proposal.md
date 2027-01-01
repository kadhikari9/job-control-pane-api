# Proposal

## Why

So far, whoever reaches the server may do everything. That's why it answers only on the computer it runs on, and a team can't use it that way. After this change, people sign in with the account they already have, a role decides what they may see and change, and the server can run where the whole team reaches it.

This change builds on `show-jobs-and-runs`, which has to be built and archived first.

## What Changes

- **Signing in:** people sign in through the identity provider of their organization, such as Keycloak, Entra ID or Okta. Jobplane never sees a password. A sign-in ends when the person signs out, after 30 minutes without a request, and after 8 hours at the latest.
- **Two roles:** a `VIEWER` sees jobs and runs. An `ADMIN` can also set things up. A role is given to a person or a group, for one environment or for all of them. Without a role, there's nothing to see.
- **Tokens for connectors:** a token can have an end date. Admins see which tokens there are, and can revoke one at once.
- **Pages for setting up:** admins create environments and tokens, and give roles, in the browser. Until now, that took a request by hand.
- **Other computers:** the server can be reached from other computers, with HTTPS in front of it.
- **BREAKING:** the management API only answers people who are signed in, so `curl` alone doesn't get in any more. Tokens that were created earlier stop working. Nothing has been released yet, so this affects only people who tried it out on their own computer.

**Left out for now:**

- **The audit trail,** which is a lasting record of who changed what. Until then, the lists show who created a token and who gave a role, but not who revoked one or took one away. It's the next change, and comes before the first release.
- **Ending someone else's sign-in.** Until then, an admin takes their role away in Jobplane, which works within a minute. If their account at the identity provider is closed, they can't sign in again, and their last sign-in ends within 8 hours.
- **Scripts that use the management API.** Until then, only people in a browser can use it.
- **The roles `OPERATOR` and `AUDITOR`.** There's nothing to operate yet, and no audit trail to read. They come together with these.
- **Tokens that may do only some things.** Everything a token can do so far is to report jobs and runs.
- **Renaming or deleting an environment.** Until then, a typo in its name stays.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

These five come from `show-jobs-and-runs`, and are in `openspec/specs/` once it's archived:

- `access`: people sign in, roles decide who may do what, tokens can end and be revoked, and the server can be reached from other computers
- `catalog`: only an admin creates environments, and people can list the ones they have a role in
- `history`: people see only the jobs and runs of environments in which they have a role
- `shared`: two more errors, for someone who isn't signed in and for something they may not do
- `ui`: signing in and out, a hint for people without a role, and the pages for setting up

## Impact

- **Code:** `jobplane-server`, most of all its module `access`, and the page in `frontend/`. The connector and the starter stay as they are.
- **APIs:** the management API gets eight operations, and creating a token takes an end date. The API for connectors doesn't change.
- **Database:** one table for roles, two for sign-ins, and six more columns for tokens.
- **Libraries:** the server gets two that the design has always planned for, the OAuth2 client of Spring Security and Spring Session JDBC.
- **Whoever runs it** needs an identity provider, something in front of the server that does HTTPS, and five new settings: the provider's address, a client ID and a secret, Jobplane's own address, and the first admins.
- **Design documents:** a trial with a real identity provider has shown some gaps. They're corrected in this change, and `design.md` lists them.
