# Security

> **Template — filled during bootstrap.** Baseline rules agents must honor in every plan and review.

## Secrets
- Secrets never enter the repo, specs, prompts, or chat. `.env` is gitignored; provide `.env.example`.
- Agents never print secret values, even when debugging.

## Input & output
- Validate external paths and command inputs at shell and TypeScript boundaries.
- Errors must not expose secrets, credentials, or unrelated workspace content.
- Shell execution and workspace file access are sensitive areas.

## AuthN / AuthZ
- Repository scripts run only within the user's authorized workspace context.
- CI uses least-privilege permissions.
- No remote or release action is invoked without explicit project configuration.

## Dependencies
- Dependencies must be minimal and pinned or locked.
- Adding a dependency requires license, maintenance, and vulnerability review.
- Keep third-party libraries out of core shell workflow behavior unless necessary and checked.

## Review lens
Security is a mandatory dimension of every independent review, not a separate afterthought phase.