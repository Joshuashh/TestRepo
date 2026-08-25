# Decisions

## Branch policy (2026-08-25)

- `team` is the active/test branch — this is where day-to-day work and pushes happen.
- `main` is production — only receives merges from `team` when ready to ship.
- GitHub's default branch should be `team`, not `main`, so new chat sessions/worktrees fork from actual working content instead of an empty `main`.
  - Attempted to set this via `gh repo edit Joshuashh/TestRepo --default-branch team` but it was blocked by the auto-mode permission classifier (shared repo setting). Run it manually, or approve the command, to complete this.
- Rejected: leaving `main` as default and just remembering to check `team` manually — too easy to repeat the confusion from earlier in this session (chat branch forked from empty `main`, `padel.html` only existed on `team`).
