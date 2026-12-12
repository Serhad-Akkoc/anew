# Conventions

> **Template — filled during bootstrap.**

## Language
- Chat language (interviews, sessions): English
- Document language (docs/, specs, plans, ADRs, review and verify reports): English
- Always English (protocol, not prose): ANEW core files, template headings and field labels,
  `Status:` values (Draft / Approved / In progress / Shipped), `Approved by / on:`, `Source:`.
- Code identifiers, branch names, and commit messages: English.
- Agent messages: English; command names, file paths, and protocol fields remain verbatim.

## Language & framework versions
- Node.js 24 in CI; VS Code API ^1.90.0; TypeScript ^7.0.2; esbuild ^0.28.2.
- Core workflow scripts are POSIX shell scripts.

## Naming
- Use existing TypeScript, shell, and file naming patterns; new types and functions use descriptive English names.
- Test files live in `extensions/vscode/test/*.test.ts`.
- Feature/spec branches use the repository's existing conventions; bootstrap uses `chore/bootstrap`.

## Error handling
- Shell scripts return explicit non-zero exit codes and print actionable errors.
- TypeScript code reports failures clearly; secrets and credentials never appear in messages or logs.

## Data rules
- Use UTC or explicitly named time zones for timestamps.
- Protocol and product text remains deterministic and English unless localization is explicit.
- Test runs start with known data and clean up state within the same step.

## Known traps
- Node.js 24/TypeScript 7 compatibility — verify in CI and the typecheck step.
- Windows shell portability — keep core scripts POSIX-compatible.

## Enforced by tooling
- TypeScript typecheck via `npm run typecheck`.
- Node tests via `npm test`.
- CI runs `./scripts/doctor --strict`, `./scripts/selftest`, and the check contract.