# Architecture

> **Template — filled during bootstrap.**

## System overview
ANEW is a modular monolith with a tool-neutral core implemented as POSIX shell scripts.
Adapters translate ANEW commands for VS Code, Claude, Codex, Cursor, GitHub Copilot, and generic tools.
The VS Code extension is a thin UI that calls core scripts and renders their status.
Workflow behavior, gates, and evidence rules live in the core and documentation rather than adapters.

## Modules / components and ownership
| Module | Single responsibility | Owns |
|---|---|---|
| `scripts/` | Execute workflow operations and verification | Core commands and exit outcomes |
| `workflows/` | Define process phases, gates, and segment boundaries | Workflow behavior |
| `prompts/` | Define role prompts and recovery ramps | Prompt behavior |
| `docs/` | Record project architecture, domain, and policies | Source-of-truth project rules |
| `adapters/` | Map core workflows onto host tools | Host-specific entry points |
| `extensions/vscode/` | Display status and invoke core scripts | VS Code UI and shell integration |

## Communication rules
Adapters and the VS Code extension call core scripts through the documented command interface.
Workflow state travels through files, Git, and script exit/output contracts.
The core must not depend on a host adapter or VS Code API.

## Forbidden dependencies (make them testable)
- Core `scripts/` and `workflows/` never import or execute VS Code extension code.
- Adapters never implement gate, spec, or verification policy independently of the core.
- The VS Code extension does not duplicate workflow decisions or write shipped spec state directly.

## Deliberately out of scope
- ANEW is not a hosted service.
- ANEW does not replace the host editor or terminal.
- ANEW does not add browser E2E coverage without a critical journey that lower layers cannot prove.