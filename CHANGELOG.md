# Changelog

All notable changes to `@stackline/cardinal` are documented here.

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196, CVE-2026-144291), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 2 vulnerabilities (previously 8).

## 1.0.1 - 2026-08-30

### Changed

- Preserve the historical `redeyed` dependency key while resolving it exactly
  to maintained `@stackline/redeyed@1.0.2`.
- Close the parser chain through maintained `@stackline/esprima@1.0.0`, which
  has no runtime dependencies.
- Require warning-free packed installs, valid dependency trees, and zero
  production and full-lockfile audit findings.
- Correct the npm publication workflow to address the local tarball path
  explicitly.

## 1.0.0 - 2026-08-26

### Added

- Native ESM entry with default and named exports.
- First-party declarations tested with TypeScript 3.9 and current TypeScript.
- Self-contained browser CJS, ESM, and global bundles.
- Named and filesystem-path themes in the library API, matching the CLI model.
- Opt-in `parser` and `parserOptions` forwarding to maintained redeyed.
- CI, CodeQL, package checks, packed-install smoke tests, and public docs.

### Fixed

- Terminate line-number processing for empty or trailing-empty input.
- Render arbitrary-width line numbers instead of failing after 99,999.
- Buffer piped CLI data by logical lines instead of arbitrary stream chunks.
- Emit exactly one line for one newline-terminated piped source line.
- Correct the async TypeScript return type to `void`.

### Changed

- Preserve dependency keys `ansicolors` and `redeyed` while resolving them to
  maintained `@stackline/ansicolors` and `@stackline/redeyed` packages.
- Restrict the npm artifact to runtime files, types, bundles, and legal docs.
