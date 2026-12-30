# Git rule

Decided by the owner on 2026-12-30. Everything not listed here follows
`.claude/skills/orchestrator/refs/git-workflow.md`.

- Each feature is built on its own branch, `feature/<feature>`, and reaches `main` through a pull request.
- `main` stays releasable. Never commit to it directly.
- The owner merges the pull request, after its checks pass.
- Push, open a pull request or release only when the owner says so.
