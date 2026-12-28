# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

What "notable" means for a published library: an entry earns a place here if it changes what a consumer
sees — an `exports` entry, an exported symbol, a schema path, a peer dependency, a runtime behaviour. Repo
plumbing that never reaches the tarball (`files` is `["dist"]`) is recorded under the release it landed in,
marked as shipping no change to `dist/`, so that a reader deciding whether to publish can tell the two
apart without reading the diff.

## [Unreleased](https://github.com/Axiumine/marketplace-common/compare/v4.6.3...HEAD)

### Changed

- **`@axiumine/koa-utils` devDependency `^9.3.0` → `^12.0.0` — ships no change to `dist/`.** The peer range stays
  `>=6`, so what a consumer may install is unchanged; the package is used by the tests only and never reaches the
  tarball. koa-utils 12 keeps the engines of 9 (`^24.14.0 || ^26.13.0`), so `.nvmrc` 26.13.1 still satisfies it.
- **`engines.node` `^24.18.0` → `^26.13.1`, `.nvmrc` 26.13.1 — ships with the next release.** Unlike the
  entries below it, this one reaches the tarball (`package.json` carries `engines`), so a consumer on Node 24
  will see an engines warning from the release that includes it. `dist/` is unchanged. The CI corepack step
  now installs a pinned corepack from `.github/tools`, because Node 25+ no longer bundles it.
- **`@axiumine/koa-utils` devDependency `^7.1.0` → `^9.1.0` (lockfile 7.2.0 → 9.1.0) — ships no change to `dist/`.**
  The peer range stays `>=6`, so what a consumer may install is unchanged. koa-utils 9 is AGPL-3.0-or-later; it is
  a devDependency, used by the tests only, and never reaches the tarball. Supersedes Dependabot pull request #26
  (8.1.0).
- **Test toolchain: vitest and `@vitest/coverage-v8` `^4.1.10` → `^5.1.0`, Stryker core and vitest-runner `^9.6.1` →
  `^10.1.1`, and `vite` `^8.3.8` as a new devDependency — ships no change to `dist/`.** vitest 5 takes `vite` as a
  required peer instead of bundling it. eslint 10.15.0 and prettier 3.10.1 land inside their ranges (lockfile only).
  mongodb stays at 7.8.x: mongoose 9.12.2 still pins `~7.8`, so 7.9.0 would add a second driver copy.
- **Package manager Yarn 1.22.22 → Yarn 4.18.1 (node-modules linker) — ships no change to `dist/`.** A fresh
  `yarn build` is byte-identical to the previous `dist/`, and `npm pack` lists the same 336 files with only
  `package.json` differing (`packageManager`, the `update` script, the new `postinstall`, and `"private": false`,
  which Yarn 4 drops on every install and which only restated the default). `yarn.lock` is regenerated in Yarn 4
  format with every resolved `name@version` kept. `prepare` stays, because `npm publish` still has to build;
  Yarn 4 never runs it on install, so a `postinstall` installs the git hooks in a clone and is a no-op wherever
  `.githooks` is absent, which includes a consumer's `node_modules`.
- **The lockfile registry filter is retired — repo-only, never in the tarball, ships no change to `dist/`.**
  `scripts/lockfile-registry-filter.sh`, its `.gitattributes` line and the `hooks:install` call to it are gone:
  a Yarn 4 lockfile records no registry URL, so there was nothing left to rewrite. The `pre-commit` backstop stays as a gate, with its comments and message reworded; a LAN mirror now
  lives in the machine's own `~/.yarnrc.yml` (`npmRegistryServer`, `unsafeHttpWhitelist`) and never reaches the
  lockfile. Publishing is unaffected: `yarn upload` still pins `--registry=https://registry.npmjs.org/`.

## [4.6.3](https://github.com/Axiumine/marketplace-common/releases/tag/v4.6.3) - 2026-11-14

**Nothing in this release changes `dist/`.** A fresh `yarn build` at this commit is byte-identical to the
`dist/` of the published `4.6.2` tarball (compared file by file), `src/` is untouched since `4.6.2`, and
`package.json` differs from `4.6.2`'s only in `version`. Every entry below is repo plumbing or a lockfile
move; the release exists to give the lockfile-level dependency fixes a published version number.

### Changed

- **`graphql-scalars` 2.0.0 → 2.0.1 in `yarn.lock` — ships no change to `dist/`.** It is the one runtime
  dependency (`dependencies`); the declared range stays `^2.0.0`, so what a consumer's own lockfile resolves
  is unchanged by this release. Recorded in the repo's commit history as the fix for CVE-2026-115887 (HIGH,
  production dependency tree), which failed the trivy gate of any branch still on 2.0.0.
- **Dev-toolchain lockfile bumps — ship no change to `dist/`.** `mongoose` 9.11.2 → 9.12.1 (it pins
  `mongodb` `~7.8`, which leaves a single `mongodb` copy and clears a `tspc` TS2322), `mongodb` 7.7.0 → 7.8.0,
  `@axiumine/koa-utils` 7.1.0 → 7.2.0, `graphql` 17.0.2 → 17.1.0, `mongodb-client-encryption` 7.2.1 → 7.2.2,
  `@typescript-eslint/eslint-plugin` and `@typescript-eslint/parser` 8.71.2 → 8.72.2, `eslint` 10.12.0 →
  10.14.0, `eslint-plugin-n` 18.4.1 → 18.5.0, `@types/node` 26.6.5 → 26.6.6, `vite` 8.3.0 → 8.3.4 and the
  transitive `fast-uri` 3.1.8 → 3.1.9. All are devDependencies or transitive; no range in `package.json`
  moved, and the peer ranges are untouched (pull requests #16, #20, #22, #24).
- **`test/redisScheme.test.mts` accepts both spellings of an environment read — ships no change to `dist/`.**
  `@axiumine/koa-utils` 7.2.0 compiles `process.env['NAME']` where 7.1.0 emitted `process.env.NAME`; the
  helpers, the exact-`'true'` flag, the scheme choice and the fail-closed refusal are unchanged, and the guard
  now matches either quoting.
- **`github/codeql-action` 4.38.3 → 4.39.3 (`init`, `analyze`, `upload-sarif`) in `.github/workflows/` — ships
  no change to `dist/`.** Workflow plumbing, pinned by commit SHA (pull requests #19 and #27).

## [4.6.2](https://github.com/Axiumine/marketplace-common/releases/tag/v4.6.2) - 2026-10-18

### Fixed

- **`sentryBeforeSend` now removes `http.query` and `url.query`**, the query string of a request as a span or
  breadcrumb attribute, wherever the scrubber walks a bag: `contexts.trace.data`, `spans[].data` and
  `breadcrumbs[].data`, matched exactly and case-insensitively like the rest of the list. Measured at
  `@sentry/node` 10.75.0 with `dataCollection.urlQueryParams` set to `false`: the query string of an inbound
  request still shipped in `http.query` on the server transaction, and that of an outgoing call in `http.query`
  and `url.query` on the client span and in `http.query` on the breadcrumbs of a transaction and of a later
  error, and the scrubber passed all of it untouched (workspace
  `docs/report/sentry-10-76-2-url-query-capture.md` §3). 10.76.2 gates them SDK-side; the two keys now stay on
  the list so the guarantee does not depend on the SDK version. Consumer-observable: an event that carried one
  of the two keys no longer does after `beforeSend` / `beforeSendTransaction`. Nothing else in the event changes.
  The URL-valued keys (`url.full`, `http.url`, `http.target`, `url`) are unchanged and still keep their path.

### Changed

- **The JSDoc of `src/others/sentryBeforeSend.mts` is corrected, and it ships** (`removeComments` is off, so the
  comments are in `dist/`; no runtime behaviour changes beyond the entry above). The `REMOVED_PREFIXES` comment
  cited `@sentry/core` 10.75.0 `filterKeyValueData.js:11`; it now cites 10.76.2, where the check is
  `shouldFilterDataKey` (`filterKeyValueData.js:8-23`, check on `:14`) and the value written is `[Filtered]`,
  not an absent attribute. The `URL_VALUED_KEYS` comment said `urlQueryParams: false` gates only
  `event.request.query_string`; on the Node SDK 10.76.2 it also reaches `event.request.url`, `url.full`,
  `http.url`, `http.target`, `url.query` and `http.query`, and the comment now says so with their call sites.
  The browser measurement in that comment is relabelled as taken at 10.69.0 and not repeated at 10.76.2. The
  `file.js:line` references in the file are re-pointed at 10.76.2, and the services' body-size option is named
  as it is spelt on `httpIntegration`, `maxIncomingRequestBodySize`.
- **`@sentry/node` 10.75.0 → 10.76.2 — ships no change to `dist/`.** It is a devDependency, imported nowhere
  under `src/`, and the guard that pins it was bumped with it and now also covers `@sentry/node-core`,
  `@sentry/opentelemetry` and `@sentry/server-utils`. The release only narrows what the SDK collects; it is
  recorded here because it is what made the two keys above worth re-measuring.

## [4.6.1](https://github.com/Axiumine/marketplace-common/releases/tag/v4.6.1) - 2026-10-17

### Changed

- **`LICENSE` is now the pristine GPL-3.0 text — ships no change to `dist/`.** GitHub's licence detector
  reported `NOASSERTION` for the file: a nine-line preamble above the GPL text held its similarity to the
  FSF's text at 88.81% against a 98% threshold. `LICENSE` is now byte-identical to gnu.org's
  `gpl-3.0.txt` (workspace ADR-056). It is the one file in this release that reaches the tarball: npm packs
  `LICENSE` and `README.md` whatever `files` says, so the licence text a consumer finds in
  `node_modules` changes while `dist/` stays byte-identical to `4.6.0`'s. That is why this is a patch.
- **The `README.md` License section now carries the identity line, the copyright notice and the GPL notice
  that used to head `LICENSE` — ships no change to `dist/`.** Documentation. `package.json`'s `license`
  field, `GPL-3.0-or-later`, is unchanged.

## [4.6.0](https://github.com/Axiumine/marketplace-common/releases/tag/v4.6.0) - 2026-09-23

### Added

- **`others/assertPasswordByteLength`**, a new export: throws the same `GraphQLError` shape
  `@axiumine/koa-utils`' `checkPwdLen` throws for a too-long password, but measures
  `Buffer.byteLength(password, 'utf8')` rather than `.length`. `checkPwdLen` counts UTF-16 code units, and
  bcrypt truncates at 72 UTF-8 **bytes** with no guard of its own — so a password heavy in emoji, accents
  or CJK characters can sit under `checkPwdLen`'s ceiling while running well past bcrypt's, and two such
  passwords that agree on their first 72 bytes then hash identically. Consumers adopt it once this release
  is out; none does yet.

### Fixed

- **A refresh token's rotation now claims the token atomically before it does anything else**, closing a
  window in which two requests presenting the same live refresh token — an ordinary multi-tab refresh
  burst — could both pass `resolveAuthorizationSession` before either had actually consumed the token, and
  both mint an independent successor session. The loser of the race now gets the same 409
  `REFRESH_RACE_RETRY` a lost race gets *after* consumption, and never reads the account.
- **`refreshSessionTokens`'s rollback no longer deletes a freshly-minted session pair when the failure
  happens after the predecessor refresh key is already gone.** `unindexSession`, the rotation's last write,
  could still throw after the old key had really been deleted; the unconditional rollback that followed
  used to delete the new pair too, leaving the caller with no working session at all for a failure that
  only ever touched a now-orphaned index row.
- **`PositionType` now declares its `Point` literal `as const`**, matching `Tier.mts` and
  `ReuseEventAction.mts`. Without it, `IShopOwnerAddress`, `ICompanyAddress` and `IUserAddress` all typed
  their GeoJSON `position.type` as plain `string` rather than the literal `'Point'` GeoJSON itself
  requires (RFC 7946), silently accepting any string at compile time.

Six hardening fixes to `src/encryption`, an internal audit of the field-encryption plugin's fail-loud
guarantees. None has a currently-reachable trigger on the platform today — each closes a gap that would
otherwise surface, silently, the day a new caller shaped its query or write differently.

- **`encryptFilter` now rejects a query operator wrapped around a whole encrypted array or sub-document**
  (e.g. `{ addresses: { $elemMatch: { city: … } } }`) instead of passing the plaintext value inside it
  through unencrypted and unrejected. `$exists` stays legal at that level, as it is on a leaf.
- **`encryptFilter` now rejects `$type` on an encrypted field unless the value is `'binData'`/`5`**, the
  only BSON type its ciphertext can ever be, instead of forwarding any other value unrewritten to a query
  that would then silently match nothing.
- **`Model.distinct()` results are decrypted again.** Its filter was already encrypted, but its result — a
  bare array of the field's own values, not a document — was never routed through `decryptDocument`.
- **`Model.bulkWrite()` is now covered by the field-encryption plugin**, the same as `insertMany` — its
  filters, updates, insert documents and replacement documents are all encrypted before the batch leaves
  the process.
- **A query-based update now gets the same `CastError` guarantee `save()` gives** for a malformed value on
  an encrypted field, instead of silently encrypting the raw, uncast value — at any depth the update names
  it, a dotted leaf key (`'personalData.birth.date'`) or a whole interior sub-document (`{ personalData }`,
  the shape both `personalData` writers on the platform actually use), not only the former.
- **`pre('save')` reverts already-encrypted fields to their original plaintext if a later field's KMS call
  throws mid-write**, instead of leaving the in-memory document a silent mix of ciphertext and plaintext.

## [4.5.0](https://github.com/Axiumine/marketplace-common/releases/tag/v4.5.0) - 2026-09-21

### Changed

- **`graphql-scalars` 1.25 → 2.0 — the one change in this release that reaches `dist/`.** `GraphQLDate` is
  the runtime `type` of the `date` field inside `GraphQLInputShopOwnerPersonalData` and
  `GraphQLInputUserPersonalData`, and the `exports` map publishes both, so every consumer's schema is now
  built against the 2.x scalar. The emitted `.d.mts` does not change — the exported symbols are still
  `GraphQLInputObjectType` from `graphql` itself — which is why this is a minor and not a major. A consumer
  that also imports `graphql-scalars` directly should move to 2.x in the same breath: two copies in one
  schema means two distinct `GraphQLDate` instances, and `graphql` rejects that the way it rejects two
  copies of itself.
- **`@sentry/node` 10.69.0 → 10.75.0 — ships no change to `dist/`.** It is a devDependency, imported nowhere
  under `src/`, and the ten version guards that pin it were bumped with it.
- **The build moved onto TypeScript 6 — ships no change to `dist/`.** `typescript` `^6.0.3`, `ts-patch`
  `^4.0.1`, `typescript-transform-paths` `^4.0.0`, `baseUrl` dropped from `tsconfig.json` and the fifteen
  path aliases relativised, with `types: ["node"]` now named explicitly because dropping `baseUrl` also
  drops the automatic `@types` sweep. ts-patch 4 refuses TypeScript 5 and TypeScript 6 errors on `baseUrl`
  (`TS5101`), so the three could only land together. This changes how `dist/` is produced, not what it
  contains: the aliases were already rewritten to relative paths by the transform rather than resolved
  through `baseUrl`.

## [4.4.0](https://github.com/Axiumine/marketplace-common/releases/tag/v4.4.0) - 2026-09-20

### Added

- **`others/retentionKeys` and `others/registrationKeys` — the last two Redis key builders that were
  living outside this package.** `retentionLockKey()` builds `<prefix>retention:lock`, the single key the
  fleet's hourly retention sweeps contend on (ADR-041); `pendingRegistrationKey(tier, email)` builds
  `<prefix>pending:<tier>:<ciphertext hex>`, where a registration lives between the form and the click
  (ADR-042). Both were template literals in a service's own `src/`, which is precisely what MC-01 forbids:
  a key built in a service can be found by no other service, so the logout service cannot reach it and a
  revocation cannot delete it. `./scripts/audit-check.sh` §1 had been failing on both since the features
  landed, and moving them here is what closes it.

  `pendingRegistrationKey` takes the address's deterministic ciphertext as a `Binary` and does the hex
  encoding itself. The encoding is part of the key shape, not formatting at the call site — a caller that
  hexed the ciphertext to arrive at the identical string would be rebuilding the shape a second time in a
  second repo, which is the drift the move exists to end. The key is the ciphertext rather than a digest
  of it because the ciphertext is already the value MongoDB indexes (ADR-043).

  Both shapes are now rows in `docs/data-model.md` §Key shapes and entries in this package's
  `test/redisKeyspace.test.mts` registry, so a third builder cannot be added to either file quietly.

## [4.3.0](https://github.com/Axiumine/marketplace-common/releases/tag/v4.3.0) - 2026-09-06

### Added

- **`others/clamSignatureFreshness` — how old the virus signatures behind a `clamd` are.** The two
  services that accept uploads prove their scanner is reachable at boot and have never asked it anything
  else, and a scanner whose signature database stopped updating six months ago answers `clean` exactly as
  fast as a current one. Nothing on this platform runs `freshclam`, no timer checks it and no alert fires
  — RISK_REGISTER R22.

  `clamSignatureFreshness(reply, now, maxAgeMs)` reads the `nVERSION` reply
  (`ClamAV 0.103.11/27412/Fri Sep 04 2026 08:31:07 GMT+0000`) and answers `fresh`, `stale` or
  `unreadable`. `parseClamSignatureDate` is exported beside it for a caller that wants the date alone.

  Three decisions a call site inherits. **It never throws** — a helper that did would take down a service
  whose scanner works, over a version string, and the honest call site would become a `catch` that
  swallows its own bugs; the caller turns `stale` into a log line and a Sentry event and carries on.
  **`now` and `maxAgeMs` are arguments**, not a clock read and a constant, so the boundary is testable
  and the threshold is the caller's policy. **A database built in the future is `fresh`**: clock skew
  between a container and the host that built the signatures is ordinary, and alerting on a negative age
  teaches the reader to ignore the alert that matters.

### Changed

- **`test:contract` now walks `dist/others/` too, which it never did.** The exports-map completeness check
  covered `models/MongoDB` and `schema` only, so any helper added under `others/` without an `exports`
  entry compiled, published, and threw `ERR_PACKAGE_PATH_NOT_EXPORTED` at the consumer's import with no
  gate in this repo seeing it. `others/` is where the session helpers and the small pure readings live, so
  consumer-facing is now the default there. Two files are allowlisted as deliberately internal —
  `Constants` and `recordKeygripHolder` — and the list is checked in both directions: an entry naming a
  file that no longer exists fails, and so does one naming a file somebody has since exported. Ships no
  change to `dist/`.

## [4.2.1](https://github.com/Axiumine/marketplace-common/releases/tag/v4.2.1) - 2026-08-31

### Fixed

- **`assertEnvShape`: two shapes from 4.2.0 refused values this platform is actually configured with.**
  Both were found by wiring the check into the nine services, which is the first place the shapes met a
  real environment rather than a table of examples.

  - `mongoUri` was parsed with `URL`, and a MongoDB connection string names *every* member of a replica
    set, comma-separated: `mongodb://db1:27017,db2:27017,db3:27017/db?replicaSet=rs0`. WHATWG `URL`
    refuses that outright — a port followed by a comma is not a port it can parse — so `URL.canParse`
    answered `false` for the exact string a replica set is reached with, and a check meant to catch a
    Redis URL in the Mongo slot would have refused the correct value instead. The scheme is now matched
    by name and the server list, after any `user:password@`, is required to name something.
  - `port` refused `0`, which is the ephemeral port `listen(0)` asks the kernel for and the value every
    integration project in the workspace binds on. The lower bound is gone rather than lowered: `\d+`
    already excludes everything below zero, so a `>= 0` would be a condition no test could tell from
    `true`. The phrase in the boot message reads **"a TCP port between 0 and 65535"** — a consumer
    asserting the old wording sees a changed string.

## [4.2.0](https://github.com/Axiumine/marketplace-common/releases/tag/v4.2.0) - 2026-08-31

### Added

- **`others/assertEnvShape` — a boot check that refuses an environment value of the wrong *kind*.** Every
  service until now asked one question of its environment, `checkRequiredEnv`'s `if (!env[name])`, and a
  string answers it. `4027x`, `true` where koa-utils compares against `'1'`, a `mongodb://` URI in the
  Redis slot and a `redis://` URL in the Mongo one are all truthy, so all four booted a service that then
  failed somewhere that does not name the cause — or, worse, did not fail at all. This is the shape half
  of `RISK_REGISTER` R04, whose trigger is an `.env` provisioned by copy from an unrelated project.

  Ten shapes, named for the format rather than for any deployment: `absolutePath`, `email`, `flag01`,
  `hostname`, `keyPrefix`, `mongoUri`, `namespace`, `origin`, `port`, `redisUrl`. `URL.canParse` plus the
  `URL` constructor is the parser for the four that are URLs, so an unspoken scheme is rejected by name
  instead of by an unreadable regex, and the host is tested separately because `new URL('redis://')` parses
  and names no server.

  ⚠️ **Shape and presence are two passes and stay two passes.** A name absent, or present and empty, is
  skipped here — `checkRequiredEnv`'s own loop owns that question and answers it first. That separation is
  what lets a *conditional* variable be shaped without being required: `REDIS_URL` is read on one Redis
  branch and ignored on the other, and the committed `env` templates ship it empty for the branch that
  ignores it.

  Every fault is reported in one message, and **no value is ever printed** — provisioning a machine is when
  this fires, one fault per restart turns that into a queue, and a boot log is the least protected place on
  the platform. `KEYGRIP_KEK` carries no shape here on purpose: its length rule belongs to `readKek`, the
  single decode site, and a second spelling of it is the drift that comment exists to prevent.

  ⚠️ **It catches a value from somewhere else, not a value that is merely wrong.** The right-looking
  password for the wrong server passes every check here and always will, because no predicate one process
  can run knows what the rest of the fleet was pointed at. That residual is the open half of R04.

## [4.1.0](https://github.com/Axiumine/marketplace-common/releases/tag/v4.1.0) - 2026-08-31

### Added

- **`others/assertRedisNamespace` — a boot probe that refuses a `REDIS_KEY` naming a namespace this
  platform was never seeded into.** `REDIS_KEY` is a prefix, so no wrong value is one Redis will refuse:
  the five services that call `loadKeygrip` already fail their boot on a wrong prefix, because the record
  they need is not there, but the four **resource** services read no such record and a wrong prefix cost
  them nothing — every session lookup missed in a namespace nobody writes, every request answered 401, and
  the service reported itself healthy throughout.

  Presence only: it reads `<REDIS_KEY>keygrip` through `keygripKey()` and asks whether `wrapped` is there.
  It never reads the KEK and never unwraps anything, because three of its four callers hold no
  `KEYGRIP_KEK` at all — they verify access tokens rather than cookies, and handing them key material to
  answer a question about a *prefix* would widen what a resource service holds for no reason.
  `readKeygrip` keeps the record's well-formedness on behalf of the services that open it.

  It throws `readKeygrip`'s own `KEYGRIP_RECORD_MISSING` code, deliberately — one string to grep — with a
  remedy line naming both causes, since from inside the process a wrong prefix and an unseeded platform are
  indistinguishable. ⚠️ **It cannot see a fleet-wide wrong prefix and is not meant to**: a seed that ran
  under the same wrong `REDIS_KEY` puts the record exactly where every service looks, which is the
  provisioning failure `RISK_REGISTER` R04 names and which no check comparing the platform against itself
  can catch.

## [4.0.0](https://github.com/Axiumine/marketplace-common/releases/tag/v4.0.0) - 2026-08-31

### Removed

- **BREAKING — the `x-introspectioncode` request bypass is gone, and with it the
  `others/isIntrospectionBypassAllowed` `exports` entry.** The header let a caller holding a shared secret
  reach the resolvers with no session at all; it was never a read-only introspection switch, and nothing in
  the platform consumed it. Schema introspection itself is unaffected — it is refused in production by
  `NoSchemaIntrospectionCustomRule` in each service's validation rules, which is a separate control and
  stays exactly as it is.

  A consumer upgrading deletes the header read from its authorization middleware, drops
  `INTROSPECTION_CODE` from `REQUIRED_ENV_VARS` and from its `env` template, and removes any import of the
  predicate. Leaving the variable set is harmless — nothing reads it — but a service that still lists it in
  `REQUIRED_ENV_VARS` will refuse to boot without a value it no longer has a use for.

### Changed

- **BREAKING — `resolveAuthorizationSession` no longer takes `introspectionCode`, and no longer answers
  `null`.** Its return type narrows from `TAuthorizationSession<TAccountData> | null` to
  `TAuthorizationSession<TAccountData>`: a refresh token that resolves to no live session is now refused
  with the same 498 it earned before, in every case, so the caller has no empty-session branch left to
  write. A consumer that narrowed the union — an `if (!session)`, a non-null assertion, a `?? ` fallback —
  can delete that code; TypeScript flags what is now unreachable.
- **BREAKING — `AUTH_BOUNDARY_CASES` is seven cases, not eleven.** `AB-08`, `AB-09`, `AB-10` and `AB-11`
  described the removed bypass and are gone. `AB-01`..`AB-07` keep their ids and their wording, so a suite
  proving those needs no edit; a suite carrying one of the four retired ids in a comment should drop that
  test with the marker. `requiredAuthBoundaryCases` and the exemption map are otherwise unchanged.
- **`constantTimeEquals` stays, with its documentation rewritten.** It is the timing-safe comparison
  primitive, not a piece of the removed feature, and it keeps its own tests. The docblock no longer names a
  particular caller, and it now states plainly the trap a call site inherits: two absent operands compare
  equal, so comparing against a secret read from configuration requires checking that the secret exists.

## [3.1.0](https://github.com/Axiumine/marketplace-common/releases/tag/v3.1.0) - 2026-08-30

### Added

- **`exports`: `./others/unpublishOwnerStorefront`** — the storefront cascade ADR-045 requires, moved here
  from the two resource services that each carried an identical copy of it. It takes an inactive shop
  owner's companies and every item filed under one of them off air, inside the caller's transaction, and
  has no inverse by design. Three call sites reach it across two services — an admin suspension and an
  admin closure on the Admin resource service, the owner's own closure on the ShopOwner one — and the
  platform owner's ruling names both hands at once: *"so disable a shop owner, by shop owner or by admin,
  unpublish companies and items"*. The body is byte-for-byte what both services already ran, so nothing
  changes for a consumer that has not yet deleted its copy.

  ⚠️ **The first `others/` module that imports models.** `Company` and `Item` come from this package's own
  `@MongoDB/` sources, which makes importing it enough to register both models on the default mongoose
  connection. Every consumer of this symbol already imports both models directly, so no consumer gains a
  connection it did not have — but a service that wanted the helper and not the collections cannot have
  one, and that is the trade the move accepts.

## [3.0.0](https://github.com/Axiumine/marketplace-common/releases/tag/v3.0.0) - 2026-08-30

### Changed

- **`deploy-local.sh` is deleted.** It built the package and copied the result into every consumer's
  `node_modules`, which left twelve repos running a build that no version number and no lockfile named,
  and that any `yarn install` silently reverted. A change consumers need is published, always — the
  release flow in `CLAUDE.md` is the only route (platform owner, 2026-08-30). Ships no change to `dist/`.

- ⚠️ **BREAKING — `exports`: `./others/operatorOnlyFields` is now `./others/adminOnlyFields`**, and the
  exported `OPERATOR_ONLY_FIELDS_SHOP_OWNER` is now `ADMIN_ONLY_FIELDS_SHOP_OWNER`. The platform owner
  ruled on 2026-08-29 that there are three human roles — admin, shop owner, customer — and that
  "operator" names none of them; the word is gone from all sixteen repos. Nothing about the *set* of
  fields changed: it is the same `notes` and `waitApprov` pair an admin may read and a shop owner may
  not. Reaches `dist/`. **The next release is therefore a major, 3.0.0**, and every consumer's
  `^2.0.0` range moves with it. Two test files import this subpath today
  (`marketplace-dev-authenticated-authorization`, `marketplace-dev-public-authorization`).
  ⚠️ A MongoDB *update operator* (`$set`, `$pull`) keeps the word — `src/encryption/` is untouched,
  and the three deterministic-encryption messages that name a refused operator still say "operator",
  because there they mean `$gt`, not a person.

- **`rotateKeygripKeys` carries a one-line `Stryker disable` and the argument behind it.** The floor on
  retirement is `>` and never `>=`: at two entries the key whose demotion instant the age test reads is
  the one the same call has just minted, so its age is zero and the test is false whichever comparison
  stands there. Reaches `dist/` — `removeComments` is off, so the comment ships. Behaviour unchanged.

### Added

- **Four account-lifecycle paths on `shopOwner` and on `user`** (`ADR-041`, `ADR-044`, `ADR-045`):
  `deletedBy` and `disabledBy` (plain `ObjectId`, deliberately **without** `ref` — the actor is an `admin`
  for an admin's decision and the account holder itself for a self-closure, and one path cannot point at
  two collections), `disabledReason` (**encrypted**, `ALGORITHM_RANDOM`) and `scrubbedAt` (plain `Date`).
  All four are optional here. Reaches `dist/`.
  ⚠️ **The five deterministic fields `ADR-029` pins are unchanged.** `ENCRYPTED_FIELDS_SHOP_OWNER` and
  `ENCRYPTED_FIELDS_USER` each gain exactly one `ALGORITHM_RANDOM` entry, which is queryable by nothing
  and equality-comparable by nothing; `test/encryption.test.mts` still asserts the same five deterministic
  paths, by whole-set equality.
  ⚠️ **A consumer cannot write these paths on `marketplace-common` alone.** The collection validators carry
  `additionalProperties: false`, so MongoDB refuses an insert or update naming an unknown path until
  `marketplace-db-setup`'s matching `collMod` migration has run against that database. *Reason mandatory
  when `disabled` is true* is that validator's `dependencies` clause, not a Mongoose `required`, so it is
  absent until the same migration lands.

- **`exports`: `./others/accountScrub`** (`ADR-041`). `buildAccountScrub(tier, accountId, at, disabled)`
  returns the one update a retention scrub is — a `$set` that overwrites every personal value a closed
  `user` or `shopOwner` holds, and a `$unset` that removes the rest — beside the placeholder constants it
  writes (`scrubbedEmail`, `SCRUBBED_PASSWORD_HASH`, `SCRUBBED_FIRST_NAME`, `SCRUBBED_LAST_NAME`,
  `SCRUBBED_TEXT`, `SCRUBBED_DISABLED_REASON`, `SCRUBBED_POSTAL_CODE`, `SCRUBBED_PROVINCE`,
  `scrubbedBirthDate`, `SCRUBBED_EMAIL_HOST`). Reaches `dist/`.
  ⚠️ **The values it hands back are plaintext and must reach MongoDB through Mongoose.**
  `fieldEncryptionPlugin` encrypts `$set` operands on the way past, including the whole-object `$set` on
  `personalData`; a caller that writes them with `Model.collection.updateOne` puts readable personal data
  into `binData` paths.
  ⚠️ **It overwrites, it does not delete.** `deleted`, `deletedBy`, `disabled`, `disabledBy` and
  `registeredAt` are in neither half — they are the record that a person held an account, which `ADR-041`
  keeps for ever. `login.email` moves to `deleted-<id>@invalid.local`, which is what frees the address for
  a fresh registration without removing a row.
  ⚠️ **The fourth argument is the document's own `disabled`, and the caller has to read it.**
  `disabledReason` is the one path that cannot simply be removed: the collection validator's
  `dependencies: { disabled: ['disabledReason'] }` clause refuses a suspended document that lacks it, and
  `disabled` survives a scrub by design. So the reason is `$set` to `SCRUBBED_DISABLED_REASON` on an account
  that was parked and `$unset` on one that never was. Passing the wrong value builds an update MongoDB
  rejects with `Document failed validation`, on exactly the accounts most likely to reach the sweep.
  ⚠️ **One caller by design: the day-30 sweep.** `ADR-046` made the retention window an *undo* window, so
  the registration confirm no longer reclaims an address early — a closed account still holding its address
  is handed back to the person rather than overwritten.

## [2.0.3](https://github.com/Axiumine/marketplace-common/releases/tag/v2.0.3) - 2026-08-28

**Recorded late.** `2.0.3` reached the registry with no entry on this page; it is written up here from the
diff rather than backdated silently. One new export, and one exception type that consumers see change.

### Added

- **`exports`: `./others/readKek`.** `readKek()` decodes `KEYGRIP_KEK` from base64 and returns the raw
  AES-256 key, or throws `KEYGRIP_KEK_MISMATCH` naming only the length it decoded to. It is the single
  decode site for the fleet, which is what makes the secrets-manager swap in `docs/PRODUCTION_HARDENING.md`
  §1 one line rather than three. Reaches `dist/`.

### Changed

- **`encryption`/`others/readKeygrip` decodes through `readKek` instead of inline.** The length check and
  its thrown message moved without alteration, so `loadKeygrip` and `readKeygrip` throw exactly what they
  threw in `2.0.2`. Reaches `dist/`.
  ⚠️ **Behaviour a consumer can see, once it adopts the export.** A caller that decoded the KEK itself with
  `Buffer.from(process.env.KEYGRIP_KEK as string, 'base64')` threw `ERR_INVALID_ARG_TYPE` when the variable
  was unset — `as string` lies to the compiler and `undefined` reaches `Buffer.from`. Calling `readKek`
  instead yields `KEYGRIP_KEK_MISMATCH`, the same refusal every other caller already got. The two reseal
  mutations in `marketplace-dev-admin-authenticated-resource` were switched over in the companion commit.
  ⚠️ **This does not make the KEK agree across processes.** `ADR-040` and the hardening page still own that;
  one decode site is not one resolution.

## [2.0.2](https://github.com/Axiumine/marketplace-common/releases/tag/v2.0.2) - 2026-08-28

**A rotation could log out the customers who asked not to be logged out.** `rotateKeygripKeys` measured its
retirement window from a key's own `createdAt`, when what the window has to cover is how long the key kept
*signing* — from its `createdAt` until the rotation that pushed it off index 0. On any cadence faster than
monthly the two diverge, and the rule dropped keys that were still verifying idle remembered sessions. The
release also carries the `@axiumine/koa-utils@7.1.0` devDependency bump that had been sitting unreleased.

### Fixed

- **`encryption/rotateKeygripKeys` — the retirement clock runs from demotion, not from minting.**
  `isTailRetirable` compares `now` against the `createdAt` of the key **in front of** the tail, which is the
  instant that demoted it — minting a key is the only thing that demotes another, so the instant was always
  in the record and `IKeygripKeyMaterial` keeps its three fields. A key minted on day 0 and demoted on day 7
  signed cookies alive until day 37; the old rule retired it on day 30. Reaches `dist/`.
  ⚠️ **Behaviour a consumer can see, in two places.** A rotation now keeps a key the previous build would
  have dropped, and `KEYGRIP_ROTATE_CAP` therefore refuses a sixth key in situations where the old rule made
  room — correctly: the room it made came out of somebody's session. The thrown message changed with it, to
  *"none of them stopped signing more than 30 days ago"*, and `marketplace-dev-admin-authenticated-resource`
  asserts it verbatim. `ADR-034` carries the amendment (2026-08-28).
- **`encryption/retireKeygripKey` — JSDoc only**, following the same correction. Reaches `dist/`.

### Changed

- **`devDependencies`: `@axiumine/koa-utils` `^7.0.0` → `^7.1.0`** (2026-08-28). Ships no change to `dist/`,
  and a consumer never installs this package's `devDependencies`. The `peerDependencies` range is left at
  `>=6` deliberately: nothing on a path this package compiles reaches the new capability, so narrowing it
  would refuse installs for no gain.
- **`test/redisScheme.test.mts` retargeted, not deleted.** Its three cases asserted that koa-utils *still*
  forced plaintext `redis://` on the cluster branch — a recorded "we cannot fix this" turns into a lie the
  moment the blocker disappears, which is what the assertion existed to catch. `7.1.0` removed it, all three
  failed, and six cases now assert the shape of the capability instead: no hardcoded scheme in the rootNodes,
  the flag carried into `defaults.socket`, the single-node URL routed through `resolveRedisUrl()`, the exact
  `=== 'true'` match, the `rediss`/`redis` choice, and the fail-closed refusal of a plaintext `REDIS_URL`.
  ⚠️ **R45 does not close** — nothing in the consuming workspace sets the flag and the dev Redis serves no
  TLS listener, so the leg is still cleartext, now by deployment rather than by upstream constraint.

## [2.0.1](https://github.com/Axiumine/marketplace-common/releases/tag/v2.0.1) - 2026-08-28

Two JSDoc blocks stop describing the production topology as undecided. `ADR-039` (2026-08-28) supersedes
`ADR-032` and writes it down, which made the shipped comments wrong the day it was accepted — and
`removeComments` is off, so those comments are in `dist/` on the registry rather than only in the repo.
**No exported symbol, signature, thrown string or runtime path changes**, and no control is relaxed:
ADR-039 §5 narrows the old standing rule instead of lifting it, so a network boundary may be cited as a
second layer and never as the whole argument. Both files now say that in the place they previously said
the topology was owed. A patch and not a `docs:` no-op purely because the tarball differs.

### Changed

- **`others/isIntrospectionBypassAllowed` — JSDoc only.** The paragraph that recorded the topology as owed
  by `ADR-032` now records `ADR-039`: Cloudflare at the edge, one application host behind a default-deny
  cloud security group, datastores on a separate host on a private segment the platform owner declares
  trusted. It then states what did **not** change — the `NODE_ENV` allowlist stays unconditional, which
  ADR-039 §5 requires by name — so the new boundary cannot be read as a licence to relax it.
  Reaches `dist/`.
- **`others/refreshRateLimit` — JSDoc only.** Same substitution on the hand-off paragraph, plus the same
  explicit *nothing is resized* clause for both buckets (named in ADR-039 §5). Reaches `dist/`.
- Of the three findings those two blocks named as bounded by one unknown, **only `R46` closed** with the
  ADR. `R45` — the Redis leg is still cleartext — is re-scored 🟢 Low and stays **open**, blocked on
  `@axiumine/koa-utils` hardcoding `redis://` in `createCluster`. Both blocks now say so, because a
  reader who saw only the closure would draw the wrong conclusion about the wire.

## [2.0.0](https://github.com/Axiumine/marketplace-common/releases/tag/v2.0.0) - 2026-08-27

One security predicate stops existing twice. `isIntrospectionBypassAllowed` was implemented here and
again in `@axiumine/koa-utils`, and two definitions of one allowlist can only ever agree by luck. This
release deletes the local implementation and forwards to the library's, which makes the library a
**runtime** requirement of that subpath rather than a compile-time convenience — the reason this is a
major and not a patch. Both halves of the change are the same breaking change, which is why they ship
together rather than costing a major twice.

### Changed

- **BREAKING — `others/isIntrospectionBypassAllowed` is now a re-export of
  `@axiumine/koa-utils/lib/isIntrospectionBypassAllowed`.** The `exports` key, the specifier and the
  returned value are all unchanged, so no consumer edits an import and the six `INTROSPECTION_CODE`
  comparison sites stay six. What changes is resolution: on `@axiumine/koa-utils` below `6.0.0` the
  subpath does not exist, so importing it now fails at load with `ERR_MODULE_NOT_FOUND` instead of
  silently returning a locally-computed answer. That is deliberate — a loud failure where the previous
  shape had none. The platform-side reasoning that has no upstream equivalent (`REQUIRED_ENV_VARS`
  interpolating an unset variable to `'undefined'`; ADR-022's wildcard bind and the topology ADR-032
  records as owed) stays in the JSDoc here.
- **BREAKING — `peerDependencies` narrows `@axiumine/koa-utils` from `*` to `>=6`.** `*` was satisfied
  by `5.9.0`, whose `verifyIntrospectionCode` compares `INTROSPECTION_CODE` with no environment gate at
  all; `6.0.0` added `isIntrospectionBypassAllowed` and made it that function's first statement. A
  consumer on npm 7+ or pnpm now fails to install against a version that would reopen the hole rather
  than installing it. `>=6` and not `^7`: `6.0.0` is what closed the gap, and `7.0.0`'s only API change
  — `uploadTemp` renamed `uploadTempImage` — is on no path this package compiles.
- `devDependencies`: `@axiumine/koa-utils` `^6.0.0` → `^7.0.0`, in step with the nine services
  (2026-08-27). A consumer never installs this package's `devDependencies`.
- The `Item` model and `IItemSchema` now say the absent `price` is permanent rather than deferred,
  citing ADR-038 (2026-08-27). Comment-only in `src/`, but `removeComments` is off, so this **does**
  reach `dist/` and the tarball differs from `v1.0.1`'s there.

### Security

- A consumer can no longer resolve a `@axiumine/koa-utils` old enough to make the
  `x-introspectioncode` authentication bypass reachable in production through the library's own
  middlewares. This platform was never exposed by it — no service here mounts those middlewares
  (`grep -rn "koa-utils/koa/middleware" BEs/*/src BEs/dev/*/src` finds only `verifySignedRefreshToken`)
  and its six comparison sites were gated by the environment allowlist — so this closes the hole for
  the **next** consumer, and for a service here that later swaps its handler for the published one.

## [1.0.1](https://github.com/Axiumine/marketplace-common/releases/tag/v1.0.1) - 2026-08-27

A directory rename in the workspace around this package, plus the repo plumbing that had accumulated
since `v1.0.0`. Exactly one string a consumer can observe changes; no behaviour does.

### Changed

- **The Redis-too-old error thrown by `assertHashFieldTTLSupport` now names `marketplace-docker-DBs/README.md`**
  rather than `docker-DBs/README.md`, following the rename of that directory. The message text is the only
  runtime-visible difference in this release — a consumer asserting on the old string must update it.
- JSDoc in `assertHashFieldTTLSupport`, `recordKeygripHolder` and `sessionKeys` follows the same rename.
  `removeComments` is off, so comments are emitted and this does reach `dist/`.
- The local npm mirror is opt-in and its host is read from yarn's own configuration rather than from a
  tracked file. Installs default to `registry.npmjs.org`; nothing in the repo names a mirror, and a
  clean/smudge filter keeps the mirror host out of the committed `yarn.lock`. `scripts/lockfile-registry-filter.sh`
  now builds the filter command from `git rev-parse --show-prefix`, so one script is correct both at a repo
  root and in a package tracked inside a larger repo. Repo plumbing — `.githooks/pre-commit`, `yarnrc`, docs.
  No change to `dist/`.
- Test coverage for the empty-hash identity path in `sessionKeys`, killing a surviving mutant. Test-only.
  No change to `dist/`.
- `CLAUDE.md` records the mandatory release flow — bump, changelog, merge, annotated tag, push, `yarn upload`
  — so a publish cannot skip a step. Documentation. No change to `dist/`.

## [1.0.0](https://github.com/Axiumine/marketplace-common/releases/tag/v1.0.0) - 2026-08-26

First published release: the whole shared library, extracted from the nine backend services that consume it.

### Added

- **Six Mongoose models**, one per collection — `Admin`, `ShopOwner`, `Company`, `User`, `Item`,
  `ItemCategory`. Field shapes are shared rather than repeated: `BaseAddressSchema`, `LoginSubDocSchema`,
  `ResetPwdSubDocSchema` and `EmailVerifySubDocSchema` are spread into the models that need them.
- **Interfaces split per model** — `IXxxModel` (the Mongoose `Document`, including instance methods such as
  `generateHashPassword`) against `IXxxSchema` (the plain data shape), so a caller that only describes data
  does not drag the document type in.
- **Redis session DTOs** for the three tiers, in three layers: `IRedisData…Common` → `…ForNode` →
  `IRedisData…`.
- **The three shared authorization-session helpers** — `resolveAuthorizationSession`,
  `findAccountForSession`, `refreshSessionTokens` — the identical body of the three
  `*-authenticated-authorization` services. The Redis client is a parameter typed as
  `ISessionReadStore` / `ISessionWriteStore`, not an import, so importing a model never requires a Redis
  install.
- **Session and refresh-token primitives**: `sessionKeys`, `hashSessionToken`, `sha256Hex`,
  `constantTimeEquals`, `newSessionLineage`, `assertRefreshLineage`, `recordReuseEvent`,
  `revokeSessionFamily`, `revokeAllSessionsForAccount`, `refreshRateLimit`, `sessionLifetime`,
  `throwRefreshRaceRetry`.
- **Tier as data, not as a permission enum** — `TIER` (`admin`, `shopOwner`, `user`), the `Tier` type,
  `isTier` for parsing a value read back out of Redis, and `assertTier` for the authorization decision.
  Role is which collection you authenticate against; there is no `role` field and no permission enum.
- **Entry guards** used by the resource services: `checkShopOwnerApproval`,
  `checkShopOwnerEmailVerified`, `checkUserAuthorizationDisDel`, `assertTurnstile`,
  `assertUnderRateLimit`, `isIntrospectionBypassAllowed`, `authBoundaryContract`, `adminOnlyFields`.
- **Field-level encryption for PII**: a Mongoose plugin (`fieldEncryptionPlugin`, `setupFieldEncryption`)
  with document, filter and update paths, a trie over the declared encrypted fields, ciphertext detection,
  and keygrip key material handling — `loadKeygrip`, `readKeygrip`, `watchKeygrip`, `wrapKeygripKeys`,
  `unwrapKeygripKeys`, `rotateKeygripKeys`, `retireKeygripKey`, `keygripFingerprint`,
  `recordKeygripHolder`.
- **GraphQL building blocks**: field-config fragments meant to be spread into a consumer's own type
  (`GraphQLBaseAddressFrag`, `GraphQLAddressFrag`, `GraphQLPositionFrag`, `GraphQLItemFrag`,
  `GraphQLItemCategoryFrag`) and the input types `GraphQLInputShopOwnerPersonalData`,
  `GraphQLInputUserPersonalData`, `GraphQLInputUserAddress`.
- **`Constants.mts`**, including `SALT_ROUNDS = 14` for `@node-rs/bcrypt`, and `sentryBeforeSend` for
  consumers that wire Sentry.
- **An exhaustive per-file `exports` map** — 83 entries, ESM only, `.mjs` runtime and `.d.mts` types.
  There is deliberately no `.` entry, no barrel, no `main` and no `types`: a file compiled into `dist/` is
  not importable until it is listed, and `test:contract` enforces that.

### Notes for consumers

- **ESM only.** `"type": "module"`, Node `^24.18.0`. The CJS build path exists in `package.json` but is
  broken and unused; only `build:esm` is the working build.
- **Peer dependencies are provided by the consuming service, not bundled**: `mongoose`, `mongodb`,
  `mongodb-client-encryption`, `graphql`, `@node-rs/bcrypt`, `@axiumine/koa-utils`, `reflect-metadata`,
  `dotenv`.
- **A consumer's mutation config must inline this package and `@axiumine/koa-utils`.** An externalised
  dependency is resolved by Node itself, which never consults vitest's mock registry, and the failure
  surfaces as a dry-run error with no mutant named.
