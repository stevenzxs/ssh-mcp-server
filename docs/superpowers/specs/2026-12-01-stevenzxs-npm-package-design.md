# Publish `@stevenzxs/ssh-mcp-server`

## Intent

Make the Windows local-path fix available through `npx -y @stevenzxs/ssh-mcp-server`, as a separately maintained package owned by npm user `stevenzxs` and hosted at `github.com/stevenzxs/ssh-mcp-server`.

## Scope

- Change package identity and public repository metadata from the upstream `@hypnosis` project to `@stevenzxs/ssh-mcp-server` and its GitHub repository.
- Release the fix as version `2.3.4`; do not overwrite or impersonate the upstream package.
- Keep the existing executable, runtime behavior, dependencies, and package access public.
- Publish only after package-content/build checks and the complete unit suite pass in a suitable Linux environment. Windows-specific path regression tests must also pass on Windows.
- Verify the published version and document its exact `npx` invocation.

## Approaches

1. **Publish a namespaced independent package (chosen).** Meets the user's request and allows independent releases; requires maintaining package metadata and future changes under the user's namespace.
2. Ask upstream to publish the fix under `@hypnosis/ssh-mcp-server`. This avoids a fork but does not provide the requested `@stevenzxs` command or independent release control.

## Non-goals and safety

- Do not edit OpenCode configuration as part of this release.
- Do not publish if Linux validation cannot be run or any release gate fails.
- Do not expose npm credentials or tokens.
- Do not change or force-update Git history on either repository.

## Release gates

Confirm npm identity and publish permission; update package metadata and version consistently in `package.json` and lockfile; run build, focused Windows path tests, full unit tests on Linux, package dry-run/content inspection; publish publicly; verify the registry version and `npx` installation/entry point.
