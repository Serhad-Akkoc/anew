# Domain

> **Template — filled during bootstrap.** The shared language between business, humans, and agents.

## Ubiquitous language
| Term | Meaning | Notes / not to be confused with |
|---|---|---|
| Spec | Approved work definition and acceptance criteria | Not a plan or implementation |
| Plan | Step-by-step implementation plan derived from an approved spec | Must record approval before build |
| Gate | Human or recorded approval stop | No next phase until the gate is resolved |
| Review | Independent read-only check of the diff against the spec | Must not be performed by the producer |
| Verify | Evidence table mapping criteria to reproducible proof | QA does not change production code |
| Ship | Human merge and release approval | Never waives an unprovable criterion |

## Business rules
- BR-1: No spec, no code.
- BR-2: No build before an approved plan.
- BR-3: The producer does not verify its own work.
- BR-4: Done requires scripts/check green and criterion evidence.
- BR-5: Tests are never weakened or deleted to reach green.
- BR-6: Shipped specs are immutable.

## Key domain invariants
- Gate state and shipped-spec state remain truthful and file-backed.
- Core workflow behavior has a tool-neutral shell interface.
- Adapters and UI components do not own independent policy.

## Sensitive areas
- Gate and verification implementation
- Shipped-spec protection
- Security rules
- Shell/process execution
- Release and packaging behavior