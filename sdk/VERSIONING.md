# SDK Versioning Policy

`@veritoken/sdk` follows [Semantic Versioning 2.0.0](https://semver.org).

## Version format

```
MAJOR.MINOR.PATCH
```

| Increment | When |
|---|---|
| `PATCH` | Bug fixes, documentation corrections, internal refactors with no API change |
| `MINOR` | New exports, new optional parameters, new client methods — all backward-compatible |
| `MAJOR` | Anything that breaks existing call sites (see below) |

## What counts as a breaking change (triggers MAJOR)

- Removing or renaming a public export from `sdk/src/index.ts`
- Changing the signature of any public method in a way that requires call-site updates (e.g. adding a required parameter, changing a return type)
- Removing a field from a public interface or type
- Changing the meaning of an existing error code in `errors.ts`
- Dropping support for a `@stellar/stellar-sdk` peer version that was previously supported

## What is NOT a breaking change

- Adding new optional fields to an existing interface
- Adding new exports to `index.ts`
- Adding new methods to an existing client class
- Internal implementation changes that don't affect the public API surface
- Updating devDependencies

## Stable vs. unstable surface

All exports from `sdk/src/index.ts` are considered **stable** and subject to this policy.

The following are **explicitly unstable** and may change in any release:
- `sdk/src/testing/mockRpc.ts` — test harness, not re-exported from the main entry point
- Any file not exported from `index.ts`

## How breaking changes are communicated

1. The `MAJOR` version is bumped in `sdk/package.json`.
2. A `## [X.0.0]` section is added to `CHANGELOG.md` with a `### Breaking Changes` subsection listing every removed/changed API.
3. A migration note is added here under [Migration guides](#migration-guides).
4. The PR description includes a `BREAKING CHANGE:` footer (conventional commits format).

## Example: future breaking change

Suppose `ContractHealth.recentEventCount` is renamed to `eventCount` in a future release:

```
CHANGELOG.md entry:

## [2.0.0] — 2025-xx-xx

### Breaking Changes
- `ContractHealth.recentEventCount` renamed to `eventCount`.
  Update: replace `.recentEventCount` with `.eventCount` at every call site.
```

## Deprecation notice template

When an API is deprecated (a `MINOR` release that announces a future `MAJOR` removal), add a notice to `CHANGELOG.md` under the releasing version's `### Deprecated` subsection and to the relevant JSDoc comment in `sdk/src/`. Use the template below so every deprecation carries the same fields.

```markdown
### Deprecated
- `OldClient.oldMethod()` — deprecated in `1.4.0`, to be removed in `2.0.0`.
  - **Deprecation date:** 2025-01-15
  - **Replacement API:** `NewClient.newMethod()` (added in `1.4.0`)
  - **Migration timing:** Migrate before the `2.0.0` release; no later than 2025-07-15.
  - **Compatibility window:** `1.4.x` through `1.x` (at least one `MINOR` release, minimum 90 days).
  - **Removal criteria:** Removed in `2.0.0` once the compatibility window has elapsed and no supported
    `@stellar/stellar-sdk` peer version requires the old method.
  - **Owner / reviewer:** @sdk-maintainer (owner), @sdk-reviewer (reviewer)
```

Field rules:

| Field | Requirement |
|---|---|
| Deprecation date | `YYYY-MM-DD` of the release that first ships the deprecation notice |
| Replacement API | Exact exported name and the version it was introduced in; write `None` if there is no replacement |
| Migration timing | A concrete deadline (date or target version), not "soon" |
| Compatibility window | The range of versions that still support the deprecated API; must span at least one `MINOR` release and 90 days |
| Removal criteria | The conditions that must hold before the next `MAJOR` may remove the API |
| Owner / reviewer | GitHub handles of the maintainer who owns the deprecation and the reviewer who confirmed it |

Notes:

- Deprecations are announced in a `MINOR` release and removed only in a `MAJOR` release, per the SemVer rules above.
- The example names, versions, dates, and handles above are synthetic; replace them with real values.
- Deprecated APIs must keep working for the entire compatibility window; do not change their behavior while deprecated.

## Migration guides

_No breaking changes yet — this section will be populated when the first MAJOR bump occurs._

## Validation record

- **Procedure:** Reviewed this document for markdown formatting, internal links (`./package.json`, `../CHANGELOG.md`, `../docs/release-process.md`), and consistency with the SemVer rules and `CHANGELOG.md` section conventions above.
- **Environment limits:** Documentation-only change; no SDK build, test suite, or network-dependent command was run. Link targets were checked by path inspection only, not by fetching remote URLs.

## Finding behavioral migration information

The authoritative record of every SDK change — including behavioral differences between versions — is **[CHANGELOG.md](../CHANGELOG.md)** at the repository root.

Each released version has its own dated section. Breaking changes appear under a `### Breaking Changes` subsection. When upgrading across a `MAJOR` bump, read that subsection first: it lists every removed or renamed API and the corresponding call-site update.

To compare two versions:

1. Open `CHANGELOG.md` and locate the section for the version you are upgrading **from**.
2. Read forward through every section up to and including the version you are upgrading **to**.
3. Any `### Breaking Changes` block in that range requires a call-site update on your end.

The version currently published to the package registry is recorded in [`sdk/package.json`](./package.json) under the `"version"` field. Do not rely on a secondary source; `CHANGELOG.md` and `package.json` are the single source of truth.

## Release process

See [docs/release-process.md](../docs/release-process.md) for the full release workflow (version bump, changelog, tag, GitHub release).
