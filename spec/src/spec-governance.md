# Specification governance

Existing dependency version updates and lockfile refreshes MAY omit canonical
edits for every author on PRs and main. Complete before/after content determines
the exemption; implementation, scripts, identities and dependency scope changes
retain mapped requirements. All functional and audit gates remain required.

Registry dependency maintenance raises the ws floor and replaces vulnerable
cross-spawn tooling through a bounded override. The existing approved
Changesets advisory exclusions remain separate and unchanged.

Canonical requirements live under `spec/src`. Protected implementation changes
MUST update the mapped chapter in the same Jujutsu change.

## Requirements

| ID         | Requirement                                                                                                                                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| AH-GOV-001 | `spec/src` MUST remain the canonical standalone specification and MUST build with mdBook.                                                                                                                                                  |
| AH-GOV-002 | Protected package, source, CLI, validation, and agent-guidance changes MUST update an owning canonical chapter in the same Jujutsu change.                                                                                                 |
| AH-GOV-003 | Every normative requirement ID MUST be unique and MUST have exactly one verification row with concrete evidence.                                                                                                                           |
| AH-GOV-004 | The repository MUST retain the extraction boundary, filter rules, representative commit mappings, and history-audit evidence.                                                                                                              |
| AH-GOV-005 | The configured spec-first gate MUST map package, source, release, and documentation changes to Architecture, Protocol, Executor, or File tools. It MUST map validation, workspace, and agent-guidance changes to Specification Governance. |

## Change map

| Protected area                                                                                                                                                                                                                                                                                               | Required chapter     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------- |
| `src/serve.ts`, `src/parse-cli.ts`, `src/cli.ts`, `src/token.ts`, `src/ws-server.ts`, `src/ws/`, `src/protocol.ts`, `src/protocol/`, `src/replay-buffer.ts`, `src/client.ts`                                                                                                                                 | `protocol.md`        |
| `src/executor.ts`, `src/executor/`, `src/acp-agent.ts`, `src/acp/`, `src/acp-session-options.ts`, `src/acp-model-catalog.ts`, `src/acp-model-inventory.ts`, `src/inventory/`, `src/cursor-model-inventory.ts`, `src/codex-model-inventory.ts`, `src/opencode-model-inventory.ts`, `src/inventory-process.ts` | `executor.md`        |
| `src/mcp-shim.ts`, `src/mcp-shim-cli.ts`, `src/tool-bridge.ts`, `src/mcp/`                                                                                                                                                                                                                                   | `executor.md`        |
| `src/file-tools/`                                                                                                                                                                                                                                                                                            | `file-tools.md`      |
| `src/cli/**`, `src/cli.ts`, `src/main.ts`, `deno.json`, `deno.lock`, `docs/cli/**`, `scripts/build-cli.ts`, `scripts/docs-cli.ts`, `scripts/smoke-cli.ts`                                                                                                                                                    | `cli.md`             |
| `package.json`, `src/index.ts`, `bin/`, `scripts/`, `docs/plans/`, `.changeset/`, `.github/workflows/`, `CHANGELOG.md`, `LICENSE.md`, `README.md`                                                                                                                                                            | `architecture.md`    |
| `spec-validator.config.mjs`, `AGENTS.md`, `pnpm-workspace.yaml`, `spec/book.toml`, `.gitignore`                                                                                                                                                                                                              | `spec-governance.md` |

The repository-owned validator configuration and pnpm workspace file remain
governance inputs, but `@lapismd/spec-validator` itself is consumed as the
published npm package when available. Removing a local validator override MUST
keep this chapter in the same change so future spec gates exercise the
published validator without weakening the mapped-change policy.

Tracked `AGENTS.md` is standing workflow: after a verified slice, commit with
Jujutsu. Do not wait for a later user request. Its consumer guidance names Deno
desktop, web, Storybook, and smoke supervisors; it does not authorize a second
native desktop host. Its dependency guidance requires published LapisMD
packages to resolve through npm semver ranges while source fixes stay owned by
their source repositories. The same guidance requires `pnpm audit` on every
check. `pnpm-workspace.yaml` MAY record overrides for patched transitive
advisories that the audit gate requires.

The dependency-automation candidate refreshes patched transitive resolutions
through those workspace overrides and uses the Deno-free spec-validator 0.2
CLI. The full audit, mapped spec-first checks, and functional lanes remain
required; this refresh adds no advisory exception or publication permission.

The November 2026 audit refresh raises the `@hono/node-server` override to
2.1.6 for `GHSA-qv5m-9pm6-hqp3` and `GHSA-jpvv-r467-5p4w`. The advisories are
fixed in the resolved production graph and are not added to the audit ignore
inventory.

The subsequent 2026-11-13 refresh raises the Hono override to 4.13.16 after
three new advisories made 4.13.11 fail the production audit. The declared MCP
SDK range and public package manifest remain unchanged; the committed lock and
source validation select the patched transitive version without an exception.

Standalone executable and operator CLI behavior is specified in [Standalone operator CLI](./cli.md). The CLI suppresses automatic token output; embedded library behavior remains compatible.

Operator implementation and executable release workflows now belong to the
sibling AI Controller. This repository validates the transport library, its
public declarations and private shim packaging; removed CLI paths remain mapped
so accidental reintroduction still requires canonical review.

The executor mapping includes `src/executor/volatile-session-store.ts`; its bounded
execution state is governed by the executor chapter and verified independently.

The 0.3.0 release resolves patched transitive URI, IP address, source-map, and
proxy address libraries through recorded workspace overrides. The Changesets
braces and sprintf-js advisories remain unpatched and block the audit gate
unless the exact exceptions accepted for 0.3.0 are recorded or upstream fixes
are available. See the dated release audit record for scope and removal rules.
