# Proposal

## Why

Since `add-sign-in`, several people can set things up, but nobody can find out later who did what. The lists show who created a token and who gave a role, but not who revoked one or took one away. After this change, every change is recorded, and people with the new role `AUDITOR` can read the record.

An admin can also sign someone out everywhere, for example when a laptop is lost. That belongs here because it's a change that others have to be able to trace.

This change builds on `add-sign-in`, which has to be built and archived first.

## What Changes

- **The audit trail:** everything that someone changes leaves an entry. It says who it was, when, what they did, and how things were before.
- **New apps and jobs:** the trail also says when an app connected, and which jobs it brought along.
- **A role for reading it:** an `AUDITOR` sees what a `VIEWER` sees, and also the audit trail, the roles and the tokens. They can't change anything. An `ADMIN` can read the trail too.
- **Signing someone out:** an admin of all environments can end all sign-ins of a person at once.
- **Pages:** one for the audit trail, and a place to sign someone out.

**Left out for now:**

- **Deleting old entries.** Until `complete-run-history`, all of them stay.
- **Who signed in, and who looked at what.** The trail has only changes. The identity provider knows who signed in.
- **Attempts that were refused.** They changed nothing, so they aren't in the trail.
- **Changes to the server's own settings,** such as the list of the first admins. They're made outside Jobplane, so it can't know who made them.
- **Scripts.** So far, only people can change something. `connect-scripts` adds the names of scripts.

## Capabilities

### New Capabilities

- `audit`: records who changed what, and shows it to those who may see it

### Modified Capabilities

- `access`: the role `AUDITOR`, and signing someone out everywhere
- `ui`: the page for the audit trail, signing someone out, and the lists of roles and tokens without buttons for auditors

## Impact

- **Code:** `jobplane-server` gets the module `audit`. The modules `access` and `catalog` tell it what has changed. The connector and the starter stay as they are.
- **APIs:** two new operations for people, `listAuditEvents` and `endSignIns`. The API for connectors doesn't change.
- **Database:** one new table.
- **Whoever runs it** has nothing new to set.
