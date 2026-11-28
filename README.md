# msprof CI practice

This repository contains real GitHub PR experiments for a 20-chapter Chinese CI course.

- `main` keeps the complete runnable teaching project and the default-branch comment receiver.
- `codex/lesson-NN` branches preserve the exact runnable snapshot for that chapter.
- Snapshot PRs are independent verification experiments, rather than a merged learning history.
- Chapters 01, 18 and 19 read configuration locally; chapter 20 also checks a documentation-only PR.
- Results are recorded using actual Actions run URLs, tested commits, jobs and artifacts.

The compile comment receiver acknowledges PR identity and a run link. Its reply does not claim the separate build pipeline passed.
