# ADR-016: API contracts are written by hand, before the code

## Status
Proposed

## Date
2027-01-01

## Context
Jobplane has two APIs, and each has several sides: the server, the Java connectors, connectors in other languages, the UI and scripts. Different people and coding agents build them, partly at the same time. They can only do that if the messages are agreed before the code is written.

So far, the design had two ways. For the connectors, JSON Schemas written by hand described each message, but not the address, the headers or the answers that belong to it. For the management API, a tool would have generated an OpenAPI file from the finished code.

Since version 3.1, OpenAPI uses JSON Schema for its messages. So one file can describe a whole API.

## Decision
- **The files in `contracts/openapi/` are the source of truth.** `connector-api.yaml` is for connectors, `management-api.yaml` for the UI and scripts, and `common.yaml` has the parts that both use. They're written by hand in OpenAPI 3.1, and replace the separate JSON Schemas.
- **A change to an API starts there.** Nothing goes in before a change needs it. From the first release on, a change only adds things ([ADR-014](ADR-014-one-version-number-and-compatibility.md)).
- **Tests keep the code and the contract together:**
  - The endpoints, parameters and fields in the code have to be the ones in the contract. springdoc-openapi reads them from the code, but only in tests.
  - Every request and every answer in the integration tests has to match the contract.
  - So does every example in the contract.
- **The files are published with each release.**

## Alternatives Considered

### Generate the contract from the code
- Pros: the two can't differ, and nobody has to write the file.
- Cons: the contract exists only after the code, so nobody else can start before. And a mistake in the code becomes part of the contract without anyone deciding it.
- Rejected: the order is the wrong way round when several sides are built at the same time.

### Generate Java classes from the contract
- Pros: the two can't differ either, and the classes write themselves.
- Cons: generated classes bring libraries of their own, which the connectors must not have ([ADR-013](ADR-013-connector-compatibility-java11.md)). They also read a request as a whole, but the server has to check every job and every event on its own.
- Rejected: it would take more code to work around the generated classes than to write our own.

### Keep the JSON Schemas for the connectors
- Pros: small files that every JSON Schema tool can read.
- Cons: they don't say which answer means what. So whoever writes a connector would need a second document, and the two could differ.
- Rejected: an OpenAPI file has the same schemas in it, and the rest as well.

## Consequences
- As soon as a contract is merged, the server, a connector and the UI can be built independently of each other.
- An API change is visible at a glance, because it's a change in `contracts/openapi/`. That's the part of a pull request to read most carefully.
- A field has to be written twice, in the contract and in the code. If someone forgets one of them, a test fails.
- The running server doesn't offer a description of its own API. Whoever needs one takes the files from the release.
- What a connector has to do besides its messages, such as waiting between two tries, isn't in the contract. That's in the specs and in [LLD §11.1](../low-level-design.md#111-connector-core).
