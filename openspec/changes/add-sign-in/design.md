# Design

## Context

See `proposal.md` for the reasons and `specs/` for the behaviour. This change builds on `show-jobs-and-runs`. Its filter chains are there already, and the one for people is still open.

[LLD §12](../../../docs/low-level-design.md#12-security-implementation) describes signing in for the finished product. So this document only says what's different from it, and what it leaves open.

**What has been tried:** a small server with Spring Boot 4.0 and Spring Security 7.0, together with a real Keycloak 26.2. Where this document says *tried*, it comes from there. Jobplane uses Spring Boot 4.2 with Spring Security 7.2 and Spring Session 4.2. Their code has been read, but not run.

## Goals / Non-Goals

**Goals:**

- The way people get in is right from the start, because everything that comes later relies on it.
- Nobody can forget to protect an operation. If someone does, the server doesn't start.
- `main` works after every group of tasks.

**Non-Goals:**

- Trying it with every identity provider. Only Keycloak is tried in this change.
- The speed that the finished product needs. There's still no load test.
- A page that looks finished.

## Decisions

### 1. Only what this change needs

| In the finished product | In this change | Comes with |
|---|---|---|
| Four roles and four permissions ([§12.3](../../../docs/low-level-design.md#123-authorization)) | The roles `VIEWER` and `ADMIN`, and the permissions `VIEW` and `MANAGE`. The lists of tokens and roles need `MANAGE` | `AUDITOR` with `add-audit-trail`, `OPERATOR` with `alert-on-failed-runs` |
| An audit trail ([§10.13](../../../docs/low-level-design.md#1013-audit-trail)) | The lists say who created a token and who gave a role | `add-audit-trail`, the next change |
| Scripts use the API with a JWT ([§12.1](../../../docs/low-level-design.md#121-filter-chains)) | Only people who are signed in use it | `connect-scripts` |
| An admin ends all sign-ins of a person ([§12.8](../../../docs/low-level-design.md#128-how-long-a-sign-in-lasts)) | An admin takes the role away | `add-audit-trail`, the next change |
| Tokens have scopes and a default service ([§12.2](../../../docs/low-level-design.md#122-agent-tokens)) | Every token may report jobs and runs | `control-jobs` and `connect-scripts` |
| Roles are kept in memory for 60 seconds | They're read with every request (decision 5) | The first load test that shows a need |
| The limit of 8 hours and the name of the group claim are settings ([§13](../../../docs/low-level-design.md#13-configuration-properties)) | Both are fixed: 8 hours, and `groups` | The first person who needs something else |
| Lists can be filtered and sorted | They come in pages, in a fixed order | The first list that gets too long |

### 2. Eight new operations

The contract gets them with the first group of tasks, and not now. `contracts/openapi/` has only what's being built, and that's still the first change.

| Operation | Request | Answer | Who |
|---|---|---|---|
| `getMe`: `GET /api/v1/me` | | `email`, `groups` and `roles`. Each of these has a `role` and an `environment`, which is `*` for all of them | Everyone who's signed in |
| `signOut`: `POST /logout` | | `200` with `continueAt`, the address where the browser goes next | Everyone. Whoever isn't signed in any more is led to the page that says so |
| `listEnvironments`: `GET /api/v1/environments` | | A page of environments, each with `id` and `name` | `VIEW` somewhere. Only the environments with a role are in it |
| `listAgentTokens`: `GET /api/v1/agent-tokens` | | A page of tokens, each with `id`, `environment`, `name`, `prefix`, `createdBy`, `createdAt`, `expiresAt`, `lastUsedAt` and `revokedAt` | `MANAGE` somewhere. Only the tokens from there are in it |
| `revokeAgentToken`: `DELETE /api/v1/agent-tokens/{id}` | | `204`, also if it's already revoked | `MANAGE` in the token's environment |
| `listRoleBindings`: `GET /api/v1/role-bindings` | | A page of roles, each with `id`, `subjectType`, `subject`, `role`, `environment`, `fromSettings`, `createdBy` and `createdAt`. The admins from the settings come first, and have no `id`, `createdBy` and `createdAt` | `MANAGE` somewhere. The roles from there and the ones for all environments are in it |
| `createRoleBinding`: `POST /api/v1/role-bindings` | `subjectType` (`USER` or `GROUP`), `subject`, `role`, and `environment`, which is a name or `*` | `201` with the new role, `409 ALREADY_EXISTS` | `MANAGE` in this environment, and for `*` in all of them |
| `deleteRoleBinding`: `DELETE /api/v1/role-bindings/{id}` | | `204` | The same as for creating it |

- **`createAgentToken`** can have an `expiresAt` from now on, and needs `MANAGE` in the token's environment. `createEnvironment` needs `MANAGE` in all environments, and the operations for jobs and runs need `VIEW`.
- **Two more addresses are only for the browser,** so they aren't in the contract: `/oauth2/authorization/jobplane` starts a sign-in, and the provider sends people back to `/login/oauth2/code/jobplane`.

### 3. Three migrations

Each comes with the group of tasks that needs it, because a migration that's on `main` is never edited. Names and types are the same as in [LLD §5](../../../docs/low-level-design.md#5-database-schema). All of this has been tried on PostgreSQL 16.

**Sign-ins.** These two tables are copied from Spring Session 4.2. As in the LLD, one thing differs: the name of a person can have 256 characters instead of 100, because an email address can have up to 254. Flyway creates them, so `spring.session.jdbc.initialize-schema` is `never`.

```sql
CREATE TABLE SPRING_SESSION (
    PRIMARY_ID             CHAR(36)      NOT NULL,
    SESSION_ID             CHAR(36)      NOT NULL,
    CREATION_TIME          BIGINT        NOT NULL,
    LAST_ACCESS_TIME       BIGINT        NOT NULL,
    MAX_INACTIVE_INTERVAL  INT           NOT NULL,
    EXPIRY_TIME            BIGINT        NOT NULL,
    PRINCIPAL_NAME         VARCHAR(256),
    CONSTRAINT SPRING_SESSION_PK PRIMARY KEY (PRIMARY_ID)
);
CREATE UNIQUE INDEX SPRING_SESSION_IX1 ON SPRING_SESSION (SESSION_ID);
CREATE INDEX SPRING_SESSION_IX2 ON SPRING_SESSION (EXPIRY_TIME);
CREATE INDEX SPRING_SESSION_IX3 ON SPRING_SESSION (PRINCIPAL_NAME);

CREATE TABLE SPRING_SESSION_ATTRIBUTES (
    SESSION_PRIMARY_ID  CHAR(36)      NOT NULL,
    ATTRIBUTE_NAME      VARCHAR(200)  NOT NULL,
    ATTRIBUTE_BYTES     BYTEA         NOT NULL,
    CONSTRAINT SPRING_SESSION_ATTRIBUTES_PK PRIMARY KEY (SESSION_PRIMARY_ID, ATTRIBUTE_NAME),
    CONSTRAINT SPRING_SESSION_ATTRIBUTES_FK FOREIGN KEY (SESSION_PRIMARY_ID) REFERENCES SPRING_SESSION (PRIMARY_ID) ON DELETE CASCADE
);
```

**Roles.** The unique constraint is also the index for finding someone's roles. `NULLS NOT DISTINCT` makes sure that nobody has the same role twice for all environments.

```sql
CREATE TABLE role_binding (
    id              uuid          PRIMARY KEY,
    subject_type    varchar(8)    NOT NULL CHECK (subject_type IN ('USER', 'GROUP')),
    subject         varchar(256)  NOT NULL,                      -- an email address in small letters, or a group
    role            varchar(16)   NOT NULL CHECK (role IN ('VIEWER', 'ADMIN')),
    environment_id  uuid          REFERENCES environment (id),   -- null = all environments
    created_by      varchar(256)  NOT NULL,
    created_at      timestamptz   NOT NULL,
    UNIQUE NULLS NOT DISTINCT (subject_type, subject, role, environment_id)
);
```

**Tokens.** Nobody knows who made the old ones, because there were no names yet. So they're deleted.

```sql
DELETE FROM agent_token;
ALTER TABLE agent_token
    ADD COLUMN token_prefix  varchar(16)   NOT NULL,             -- e.g. jp_agt_3f9a
    ADD COLUMN created_by    varchar(256)  NOT NULL,
    ADD COLUMN created_at    timestamptz   NOT NULL,
    ADD COLUMN expires_at    timestamptz,
    ADD COLUMN last_used_at  timestamptz,
    ADD COLUMN revoked_at    timestamptz;
```

The filter that checks a token reads its row anyway. It writes `last_used_at` only if the old value is more than a minute ago. So a busy app causes one write a minute, and not one for each batch.

### 4. How someone signs in

```text
the page finds out that nobody is signed in
  → /oauth2/authorization/jobplane            the server starts a session, with what it needs to check the answer
  → the provider                              the person signs in there
  → /login/oauth2/code/jobplane?code=…        the server exchanges the code, checks the ID token, asks for the user info
  → /                                         signed in, with a new session ID. The page goes where the person wanted to go
```

Spring Security does most of this, with PKCE switched on. What we add or change:

- **Who someone is:** the address from the claim `email`, in small letters, and the groups from the claim `groups`. The provider can put them into the ID token or into its user info.
- **What's stored:** the session holds only classes of Spring Security, so an upgrade of Jobplane can't break it ([LLD §16.2](../../../docs/low-level-design.md#162-what-two-versions-share)). The address in small letters replaces the claim `email`, so that no class of ours is needed for it. The provider's access token isn't kept, because nothing uses it.
- **Nobody gets in with an unconfirmed address.** The address is someone's name everywhere in Jobplane. Whoever could choose any address could act as someone else.
- **Strangers leave nothing behind.** Spring Security normally remembers the address of a request that it turns down. For that, it starts a session, which would be a row in the database for each `401` (*tried*). So the request cache is switched off, and the page remembers the address itself (decision 8).
- **A stranger always gets `401`,** also when they want to change something. Spring Security checks the CSRF header first and would answer `403` (*tried*). But that means "your role isn't enough", and leads people to the wrong place.
- **Failures end on a page:** a handler of our own sends the browser to `/sign-in-failed`, with one of four reasons: `PROVIDER_UNAVAILABLE`, `EMAIL_MISSING`, `EMAIL_NOT_CONFIRMED` or `FAILED`. The log has the same reason and no names. This handler has to be set in two places, for the start of a sign-in and for its end. If the first one is forgotten, people see a plain `500` (*tried*).
- **A sign-in that can't be read any more:** Spring Session would fail with every request, and the page's own requests would even keep this session alive. So the converter that reads it returns `null` and writes a warning into the log. The person then counts as signed out.
- **If the database is gone,** nobody can tell whether someone is signed in. The exception comes from a filter of Spring Session, so the error handler never sees it, and people would get a `500`. A small filter in front of all others passes it on, and the answer is a `503` like everywhere else.
- **The 8 hours** are counted from the time in the ID token, as in [LLD §12.8](../../../docs/low-level-design.md#128-how-long-a-sign-in-lasts). `SessionMaxAgeFilter` asks a `Clock`, so no test has to wait.

### 5. Roles are read with every request

```sql
SELECT role, environment_id FROM role_binding
WHERE (subject_type = 'USER' AND subject = :email)
   OR (subject_type = 'GROUP' AND subject = ANY (:groups));
```

PostgreSQL finds the roles of a person through the index, also among 20,000 others (*tried*). The admins from the settings are added in the code.

The LLD keeps roles in memory for 60 seconds. That's faster, but it's also a second place to look when something is wrong, and nobody knows yet whether it's needed. The specs promise only "within a minute", so it can be added later without changing them.

The checks themselves are the ones from [LLD §12.3](../../../docs/low-level-design.md#123-authorization): a rule at every operation, a check at the start that finds missing ones, and a test that calls every operation as five different people. Lists are filtered in the query, so their pages and totals are right.

### 6. One address, and cookies that fit it

`jobplane.server.public-url` is the address under which people open Jobplane. Everything else follows from it:

| | `https://jobplane.example.com` | `http://localhost:8080` |
|---|---|---|
| For | A team | Trying it out, and developing |
| Session cookie | `__Host-JOBPLANE_SESSION`, with `Secure` | `JOBPLANE_SESSION` |
| CSRF cookie | `__Host-XSRF-TOKEN`, with `Secure` | `XSRF-TOKEN` |
| The server listens on | All addresses, or the one in `server.address` | `127.0.0.1`, or the one in `server.address`, for example in a container |

- **What's allowed:** `https://` with a host and maybe a port, and nothing behind it. `http://` works only with `localhost`, `127.0.0.1` and `[::1]`. With anything else, the server doesn't start. The provider's address follows the same rule, because the client secret goes there.
- **`__Host-`** tells the browser that only this exact host may set the cookie. Otherwise, another app on the same domain could set the CSRF cookie, and would then know its value.
- **No `Secure` on localhost:** Chrome and Firefox accept it there, but Safari doesn't ([WebKit bug 232088](https://bugs.webkit.org/show_bug.cgi?id=232088)).
- **`Secure` comes from this setting,** and not from the request. Something else does the encryption, so every request looks unencrypted to the server.
- **The server believes only this setting.** It builds the addresses for the provider from it, sends relative redirects, and ignores headers such as `X-Forwarded-Host`, because anyone can send those. In Kubernetes, Spring Boot would trust them by default. So `server.forward-headers-strategy` is `none`.
- **The check of the host name goes away** (decision 6 of `show-jobs-and-runs`). If another website points a name of its own at this server, the browser doesn't send Jobplane's cookie along.

### 7. When the provider doesn't answer

This is [LLD §12.7](../../../docs/low-level-design.md#127-when-the-identity-provider-is-down), with two corrections:

**Nobody waits in line.** The LLD named a class of Spring Security for loading the provider's settings at the first sign-in (`SupplierClientRegistrationRepository`). It lets only one request at a time do that. If five people sign in at once while the provider hangs, they wait 5, 10, 15, 20 and 25 seconds (*tried*). A small class of our own loads the settings without a lock. Then everyone waits 5 seconds (*tried*).

**Four calls go to the provider, and each needs a time limit:** 2 seconds to connect, and 5 for the answer.

| Call | Spring's own limit | Where ours is set |
|---|---|---|
| Loading the provider's settings | 30 seconds | In the same class of ours |
| Exchanging the code | None. There was no answer after 15 seconds (*tried*) | `RestClientAuthorizationCodeTokenResponseClient` |
| The user info | None | `DefaultOAuth2UserService` |
| The keys that prove the ID token | 30 seconds | A `JwtDecoderFactory` of our own, because Spring's can't be given one |

- **No automatic retry.** The code from the provider works only once, and a person is waiting who can press a button.
- **Which reason the page shows:** it's `PROVIDER_UNAVAILABLE` if one of the causes of the exception is an `IOException`. Spring's error codes don't tell an outage from a wrong setting.

### 8. The page

There are seven addresses now: `/`, `/jobs/{jobId}`, `/setup/environments`, `/setup/tokens`, `/setup/roles`, `/sign-in-failed` and `/signed-out`. A small hook can still tell them apart, so there's no router library.

- **Coming back:** when the page gets a `401`, it writes its address into `sessionStorage` and starts a sign-in. Afterwards, the server always leads to `/`, and the page goes to the address that it has written down. So no link can lead people to another website after they've signed in.
- **No endless loop:** the page starts a sign-in by itself only once. If the next answer is a `401` again, it says that signing in didn't work, and shows a button.
- **Signing out** is a request with `fetch`, because it needs the CSRF header. Such a request can't lead the browser to another website, so the answer only names the address (`continueAt`), and the page goes there.
- **If that address is Jobplane's own page,** the provider wasn't told, and the page says so. That happens if the provider can't be reached, or has no address for signing out.
- **Nothing stays visible:** before the page leaves, it drops all its data. Browsers keep a page in memory, and would show it again with the "back" button.
- **The end of a token** is a day that people choose. The token works until this day is over in their time zone.
- **While developing,** Vite delivers the page and passes `/api`, `/oauth2`, `/login` and `/logout` on to the server. `public-url` is then the address of Vite.

### 9. Keycloak for trying it out, and for a few tests

`compose.yaml` also starts Keycloak. It loads a realm from a file, with an admin, a viewer who gets their role through a group, and someone without a role. Their password and the client secret come from `.env`, which isn't in the repository. This file can name variables, so it contains no secret (*tried*).

- **Only the tests of whole flows need Keycloak.** All others sign someone in with Spring Security's own test support, which takes a few milliseconds.
- **Its image has no `curl`.** So the health check opens a connection with `bash` itself.

The alternative was a small fake provider for the tests. But then nobody would notice if Jobplane and a real provider didn't fit together.

### 10. First everyone can sign in, then everyone has to

| From this group of tasks on | What changes |
|---|---|
| 3 | People can sign in |
| 5 | The page asks them to |
| 7 | The server insists, and roles decide |
| 13 | Other computers can reach the server |

In any other order, `main` would be unusable for a while, or open to others before anyone checks who they are. One gap is left: from group 7 to group 10, there's no page yet for creating environments and tokens. Until then, the README says how to do it in the browser's console.

From group 5 on, the older tests of the page have to sign in first, and from group 7 on, all older tests that use the management API. In both groups, the first task does that with a helper, before any code is written, and changes nothing else in these tests. So nobody has to touch a test to make the build pass.

## Corrections to the design documents

The trial and the work on the specs have shown these gaps. They're corrected in this change:

| Where | What was wrong | How it is now |
|---|---|---|
| [LLD §8](../../../docs/low-level-design.md#8-error-handling) | It didn't say what happens if the database is gone before anyone knows who's asking | That's a `503` too |
| [LLD §12.1](../../../docs/low-level-design.md#121-filter-chains) | Every request of a stranger would have started a session | The request cache is off |
| [LLD §12.1](../../../docs/low-level-design.md#121-filter-chains) | A stranger who wanted to change something got `403` | They get `401` |
| [LLD §12.1](../../../docs/low-level-design.md#121-filter-chains), [ARCH §8.6](../../../docs/system-architecture.md#86-sign-in-and-every-ui-request) | Only the session cookie was tied to the host, and nobody could have signed in on localhost with Safari | The CSRF cookie is tied to it too, and localhost has cookies of its own |
| [LLD §12.3](../../../docs/low-level-design.md#123-authorization), [§12.8](../../../docs/low-level-design.md#128-how-long-a-sign-in-lasts) | With an unconfirmed address, only the roles for this address didn't count. But such a person could still act under someone else's name | They don't get in |
| [LLD §12.7](../../../docs/low-level-design.md#127-when-the-identity-provider-is-down) | In an outage, people waited in line for the provider's settings | Everyone waits only for their own try |
| [LLD §12.7](../../../docs/low-level-design.md#127-when-the-identity-provider-is-down) | It didn't say which calls need a time limit, and that two of Spring's own have none | It names all four |
| [LLD §12.7](../../../docs/low-level-design.md#127-when-the-identity-provider-is-down), [§12.8](../../../docs/low-level-design.md#128-how-long-a-sign-in-lasts) | It didn't say what people see when signing in fails, how they get back to their page, and how the page signs them out | It says all three |
| [LLD §13](../../../docs/low-level-design.md#13-configuration-properties) | It didn't say which addresses are allowed in `public-url` | It has the rules, also for the provider's address and for forwarded headers |
| [LLD §16.2](../../../docs/low-level-design.md#162-what-two-versions-share) | A stored sign-in that can't be read any more made every request fail | It counts as signed out |
| [ARCH §6.4](../../../docs/system-architecture.md#64-controls-by-layer) | The limit on requests didn't cover the start of a sign-in, which writes a row to the database | It covers `/oauth2` too |

## Risks / Trade-offs

- [Only Keycloak has been tried] → Other providers follow the same standard (OpenID Connect). The instructions name the claims that Jobplane needs, and say what has been tried.
- [Entra ID leaves the groups out if someone is in more than 200] → They then have only the roles for their own address. The instructions say how to send only the groups that Jobplane needs. An Entra ID address that's shared by all companies (`common`) doesn't work, because the provider's settings have to name exactly the configured address. So nobody from another company gets in.
- [The first admin's address has a typo in the settings] → This person can sign in, and sees the page for people without a role. It shows the address that Jobplane knows them by.
- [Whoever can read the database can take over a sign-in] → Spring Session stores the IDs as they are. They work until the sign-in ends, 8 hours at most. So access to the database stays with the server and the people who run it.
- [Anyone can start sign-ins and never finish them, and each is a row in the database] → These rows are gone after 30 minutes. Whatever stands in front of the server has to limit the number of requests ([ARCH §6.4](../../../docs/system-architecture.md#64-controls-by-layer)).
- [The address for signing out contains the ID token] → That's how the standard works. The token says who someone is, but nobody can use Jobplane with it.
- [After a failed sign-in, the provider may still know the person] → "Try again" then uses the same account. To use another one, they have to sign out at the provider first, and the page says so.
- [Roles are read from the database with every request] → It's one query with an index. If a load test shows that it's too much, the LLD already has a cache for it.

## Migration Plan

Nothing is released yet. Whoever has tried out the first change does this:

1. Start Keycloak with `docker compose up -d --wait`, or set up Jobplane at their own provider.
2. Add the five new settings: the provider's address, the client ID, the client secret, `public-url` and the first admins. If one is missing, the server doesn't start, and names it.
3. Start the server. It adds the tables, and deletes the old tokens.
4. Sign in as an admin, create new tokens, and give them to the apps.

To go back to the old version, throw the database away.

## Open Questions

- Does Keycloak start in GitHub Actions the same way as on our own computers? Locally it does. If it doesn't there, only the way of starting it changes.
- Should people be able to choose another account after a failed sign-in? The standard has a parameter for it (`prompt`), but not every provider treats it the same way.
