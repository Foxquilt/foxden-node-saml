# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Foxquilt fork of the open-source `node-saml` library, published as `@foxden/node-saml`. Provides SAML 2.0 authentication for Node.js. The primary export is the `SAML` class. Consumed by `foxden-saml-passport` and the auth service.

## Key Commands

```bash
# Build (compiles TypeScript src/ → lib/)
yarn build          # or: npm run build / npx tsc

# Test (builds first, then runs mocha with nyc coverage)
yarn test           # npm run build && nyc mocha --config .mocharc.json

# Watch modes for development
yarn tsc-watch      # TypeScript compiler in watch mode
yarn lint-watch     # ESLint in watch mode
yarn watch          # All watchers concurrently

# Linting
yarn lint           # ESLint + prettier-check
yarn lint:fix       # ESLint --fix + prettier-format

# Release (cleans, installs, lints, tests, builds, then release-it)
yarn prerelease && yarn release
```

Note: Tests use **npm scripts** internally (e.g. `npm run build`) even though the repo has a `yarn.lock`. Use `yarn test` at the top level.

## Structure

```
src/                  # TypeScript source (compiled to lib/)
  index.ts            # Public exports
  saml.ts             # Core SAML class — authentication flows, request/response handling
  types.ts            # All TypeScript interfaces and types
  crypto.ts           # PEM normalization, key utilities (RFC7468 compliant)
  xml.ts              # XML parsing, signature validation, xpath helpers
  algorithms.ts       # Signature algorithm definitions
  constants.ts        # Default values (identifier format, etc.)
  date-time.ts        # Timestamp generation and parsing
  in-memory-cache-provider.ts  # Default CacheProvider implementation
  metadata.ts         # SP metadata generation
  saml-post-signing.ts  # HTTP-POST binding request signing
  utility.ts          # Assertion helpers
lib/                  # Compiled output (git-ignored, built by `prepare`/`build`; do not edit)
test/                 # Mocha test specs (.spec.ts files)
  samlTests.spec.ts
  samlRequest.spec.ts
  saml-post-signing-tests.spec.ts
  tests.spec.ts
  xml.spec.ts
  crypto.spec.ts
  cache.spec.ts
  test-signatures.spec.ts
  types.ts            # Shared test fixtures/certs (e.g. TEST_CERT_SINGLELINE, TEST_CERT_MULTILINE)
  static/             # Test certificates, XML fixtures
```

## Key Exports

From `src/index.ts`:
- `SAML` — main class (instantiate with `SamlConfig`, then call `getAuthorizeUrlAsync`, `validatePostResponseAsync`, etc.)
- `generateServiceProviderMetadata` — generates SP metadata XML
- All TypeScript types: `SamlOptions`, `SamlConfig`, `Profile`, `CacheProvider`, `CacheItem`, `ValidateInResponseTo`, etc.

## Architecture Notes

- Compiled output goes to `lib/` (set as `"main"` in package.json). `lib/` is git-ignored (not committed) — it's built by the `prepare` script (`tsc`) before publish and shipped to consumers only via the npm tarball (`files` includes `lib`, `README.md`, `LICENSE`).
- `prepare` runs `tsc` automatically on `npm publish` and on `npm install` when this package is pulled in as a git dependency, so `lib/` doesn't need to be pre-built for those cases.
- TypeScript target is `es2018`, module format is `commonjs`.
- The `CacheProvider` interface must be implemented by consumers to handle `InResponseTo` replay prevention. A default `InMemoryCacheProvider` is included but not suitable for multi-instance deployments.
- XML signature validation uses `xml-crypto`; encryption uses `xml-encryption`; parsing uses `@xmldom/xmldom` + `xml2js`.
- Test framework is **Mocha + Chai + Sinon** (not Jest) with nyc for coverage.

## CI

- `engines.node` is `>= 22`. CircleCI (`.circleci/config.yml`) runs `npm run lint:fix`, `build` and `test` on Node 22 for every push, and publishes with `npm publish` only on tags matching `<major>.<minor>.<patch>`.
- `.github/workflows/workflow.yml` also runs `npm ci` + `npm test` (plus an `npm update` re-run and Codecov upload) on pushes/PRs to master; its matrix still lists Node 14.x/16.x/18.x alongside 22.x, which is older than `engines`. `codeql-analysis.yml` runs CodeQL.

## Versioning

Current version is `5.1.1`. The `CHANGELOG.md` is generated via `yarn changelog` (uses `gren`). Releases are managed with `release-it`.

## Agent skills

### Issue tracker

Issues are tracked in Jira project NCP (`https://foxquilt.atlassian.net`), via the `jira-housekeeping` skill. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), applied as Jira labels on NCP tickets. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
