---
name: vssw-scaffold-idempotent-api
description: >
  Scaffolds a REST API endpoint with the house conventions — idempotency keys,
  Problem Details errors and HATEOAS links. Use this skill when asked to create
  a POST, PUT, PATCH or DELETE route in the backend.
---

# Scaffold Idempotent API Skill

House REST conventions. Full rules: `docs/rules/rules/jvm.md`. Idempotency, error mapping and links are subsystems: read `docs/rules/rules/subsystems.md`, and use the project's existing one (`docs/subsystems.md`) before building.

**Contract first.** Write or update `openapi.yaml` before the code, generate the server interface, then implement it. Commit the generated code; CI regenerates it and fails on a diff, lints the contract with Spectral and diffs it with oasdiff. The version is in the path (`/api/v1`), and a breaking change is a new version. Never annotate a controller and let a spec fall out of it.

## 1. Idempotency keys — every POST

`PUT` and `DELETE` are idempotent by definition, and `GET` is safe. **Only `POST` needs a key**, and every `POST` takes one unless a repeat is harmless; then mark it `x-idempotency-exempt` with the reason in `openapi.yaml`. Updates are protected by `ETag` and `If-Match` instead: the aggregate's table has a `version` column, checked and incremented on each update, `GET` returns it as the `ETag`, and an update without a matching `If-Match` gets `412`. Do not put an `Idempotency-Key` requirement on `PUT`/`PATCH` — it is ceremony that buys nothing.

Client sends `Idempotency-Key: <uuid>`. Server behaviour:

| Key state | Response |
|---|---|
| New | Process, store key → response, return it |
| Already completed | Return the **stored** response. Do not re-execute. |
| Still in flight | `409 Conflict` |
| Reused with a different body | `422 Unprocessable Content` |

Store keys in a **Postgres table** with the response body and a TTL, written in the same transaction as the work. Redis is not in the default stack — do not introduce it for this.

The key belongs to the user's *intent*, not the network request: it is generated once, before the first attempt, and reused across retries. A key regenerated per retry defeats the whole mechanism.

## 2. Errors — RFC 9457 Problem Details

**RFC 9457** (which obsoletes RFC 7807), media type `application/problem+json`:

```json
{
  "type": "https://api.example.com/errors/out-of-credit",
  "title": "Insufficient credit",
  "status": 422,
  "detail": "Your balance is 30, but that costs 50.",
  "instance": "/api/v1/accounts/12345"
}
```

- Map domain errors to problem types in one `@RestControllerAdvice` at the adapter.
- `400` for malformed input, `422` for a broken domain rule, `404` for a resource the caller may not see, `403` for a forbidden action on a visible one.
- `type` is a stable URI and part of the contract — clients branch on it.
- Never expose stack traces, SQL or framework exceptions in `detail`.

## 3. HATEOAS links

Responses carry `_links` for what the caller may do next, **given the resource's state and their permissions**. If the caller may not cancel, omit the `cancel` link — absence is the authorisation signal.

```json
{ "id": "123", "status": "PENDING",
  "_links": { "self": { "href": "/api/v1/orders/123" },
              "cancel": { "href": "/api/v1/orders/123/cancel" } } }
```

Build links with Spring HATEOAS (`EntityModel`, `linkTo`), never by concatenating URL strings.

## 4. Also enforce
- Validate request DTOs at the boundary with `jakarta.validation`; domain types validate in their own constructors.
- Authorise every use case with `@PreAuthorize` or an explicit check, and test that a caller without the permission gets `403`, or `404` for a resource they may not see.
- Never return an unbounded collection — paginate with `page`, a capped `size` and `sort` (`sort=-createdAt`); return total items and pages, with `next` and `prev` in `_links`.
- Resources are nouns: `POST /api/v1/orders`, not `POST /createOrder`.
- Controllers map DTOs to domain types and delegate. No business logic, and never expose a domain entity directly as JSON.

## 5. Test
Replay a key and get the stored response, reuse it with a different body (`422`), send a stale `If-Match` (`412`), and call without the permission. Use Testcontainers with real Postgres.

## Smells
`Idempotency-Key` demanded on a `PUT`, RFC 7807 cited, a bespoke `{"error": "..."}` shape, Redis added solely for idempotency, a retried payment charging twice, a `cancel` link the caller cannot use, an unpaginated list endpoint.
