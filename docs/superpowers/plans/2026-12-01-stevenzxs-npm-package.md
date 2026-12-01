# Publish `@stevenzxs/ssh-mcp-server` Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish the Windows SCP path fix as public npm package `@stevenzxs/ssh-mcp-server@2.3.4` from `github.com/stevenzxs/ssh-mcp-server`.

**Architecture:** Rebrand only npm package metadata to the independent GitHub repository and use a unique patch release version. Validate on Windows for the path regression and on Linux for the complete unit suite before publishing; then verify registry and `npx` installation.

**Tech Stack:** Node.js 24, npm 11, TypeScript, Vitest, npm Registry, GitHub.

**Spec:** `docs/superpowers/specs/2026-12-01-stevenzxs-npm-package-design.md`

## Global Constraints

- Publish package name `@stevenzxs/ssh-mcp-server` at version `2.3.4` with public access.
- Use repository URL `https://github.com/stevenzxs/ssh-mcp-server` for package metadata.
- Never expose npm credentials or tokens.
- Do not modify OpenCode configuration or rewrite either repository's Git history.
- Do not publish unless Windows regression tests and the complete Linux unit suite pass.

## Review Focus

- Registry identity/scope: ensure the logged-in user is `stevenzxs` and the scope permits public publish.
- Version normalization: ensure npm does not collapse a version to an existing version; publish only `2.3.4`.
- Provenance/source: ensure package repository metadata points to the fork, not upstream.
- Artifact contents: ensure `dist`, license, docs, and executable are present, without secrets or development-only files.
- Cross-platform regression: verify Windows drive and UNC path normalization, plus all unit tests on Linux.

---

### Task 1: Update npm package identity

**Files:**
- Modify: `package.json`
- Modify: `package-lock.json`

**Interfaces:**
- Produces package identity `@stevenzxs/ssh-mcp-server@2.3.4` and repository/homepage/bugs URLs for `stevenzxs/ssh-mcp-server`.

- [ ] **Step 1: Confirm registry identity and current package absence**

Run: `npm whoami`
Expected: `stevenzxs`.

Run: `npm view @stevenzxs/ssh-mcp-server versions --json`
Expected: package not found, confirming `2.3.4` is not already present.

- [ ] **Step 2: Update package metadata**

Set `name` to `@stevenzxs/ssh-mcp-server`, `version` to `2.3.4`, `mcpName` to `io.github.stevenzxs/ssh-mcp-server`, `author` to `stevenzxs`, and repository/homepage/bugs URLs to `https://github.com/stevenzxs/ssh-mcp-server`. Keep license, dependencies, bin, and publish access unchanged.

- [ ] **Step 3: Synchronize lockfile root metadata**

Update the root package name/version and root package metadata in `package-lock.json` to match `package.json`; leave dependency resolutions unchanged.

- [ ] **Step 4: Verify identity and diff**

Run: `npm pkg get name version mcpName author repository homepage bugs`
Expected: all values match the approved independent package identity.

Run: `git diff --check`
Expected: no whitespace errors.

### Task 2: Validate Windows path regression and build

**Files:**
- Test: `tests/unit/ssh-args.test.ts`
- Source: `src/runner/ssh-args.ts`

- [ ] **Step 1: Run focused Windows SCP argument tests on Windows**

Run: `npx vitest run tests/unit/ssh-args.test.ts`
Expected: 87 tests pass, including Windows drive-letter and UNC path cases.

- [ ] **Step 2: Build the package**

Run: `npm run build`
Expected: TypeScript compilation succeeds.

### Task 3: Validate full suite and npm artifact on Linux

**Files:**
- Inspect: `package.json` `files` and `publishConfig`
- Inspect generated npm tarball (do not commit it)

- [ ] **Step 1: Run the full unit suite on Linux**

Run: `npm run test:unit`
Expected: all unit tests pass with no platform skips masking failures.

- [ ] **Step 2: Run publish lifecycle checks on Linux**

Run: `npm publish --dry-run --access public`
Expected: build and `prepublishOnly` complete; package is packable; no actual publication occurs.

- [ ] **Step 3: Inspect packed file list and metadata**

Run: `npm pack --dry-run --json`
Expected: package name/version are `@stevenzxs/ssh-mcp-server@2.3.4`; `dist/index.js`, declarations, README, and LICENSE are included; no credentials, local config, or test artifacts are included.

### Task 4: Publish and verify

**Files:**
- No source changes.

- [ ] **Step 1: Reconfirm npm account and exact package target**

Run: `npm whoami`
Expected: `stevenzxs`.

Run: `npm view @stevenzxs/ssh-mcp-server@2.3.4 version`
Expected before publish: version not found.

- [ ] **Step 2: Publish the public package**

Run: `npm publish --access public`
Expected: npm confirms `@stevenzxs/ssh-mcp-server@2.3.4` published. If any gate fails, stop without publishing.

- [ ] **Step 3: Verify registry and `npx` execution**

Run: `npm view @stevenzxs/ssh-mcp-server@2.3.4 version dist.tarball`
Expected: version `2.3.4` and a registry tarball URL.

Run in a clean temporary directory: `npx -y @stevenzxs/ssh-mcp-server@2.3.4 --help`
Expected: package installs and starts its CLI entry point without missing-module errors.

- [ ] **Step 4: Report release state**

Record package name/version, registry verification, tarball contents, platform test results, and note that consumers may use `npx -y @stevenzxs/ssh-mcp-server@2.3.4`. Do not edit OpenCode configuration.
