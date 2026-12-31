# En Croissant contribution backlog

Updated 2026-12-31 (Pacific time).

## Goal

Contribute small, independently useful improvements to En Croissant that support deliberate chess study and manual game analysis. Favor upstream contributions over a long-lived divergent fork.

## Repository workflow

- Upstream: [franciscoBSalgueiro/en-croissant](https://github.com/franciscoBSalgueiro/en-croissant).
- Fork: [deadhedd/en-croissant](https://github.com/deadhedd/en-croissant).
- Starting upstream commit: `2da2fc53b38d4f969f68309bbc09f9fcf374040d`. Fork and upstream master were identical upon verification.
- Keep `master` aligned with upstream. This planning branch is not intended for an upstream PR.
- Branch each contribution from a freshly synchronized `master`; do not base feature branches on the planning branch.
- Review [upstream contribution guidelines](https://github.com/franciscoBSalgueiro/en-croissant/blob/master/CONTRIBUTING.md), search for duplicate issues and PRs, and discuss scope with maintainers before significant implementation.
- Build, test, format, lint, and update translations as required by upstream. Submit small, focused PRs after review. Do not describe untested work as verified.
- Recheck upstream status before starting any backlog item.

## Candidate backlog

| Priority | Candidate | Status / next step |
| --- | --- | --- |
| 0 | Chess.com Daily-game incremental sync | Confirmed by user: 232/238 displayed and completed Daily games absent. Upstream [#1059](https://github.com/franciscoBSalgueiro/en-croissant/issues/1059), duplicate [#1075](https://github.com/franciscoBSalgueiro/en-croissant/issues/1075). Repair before feature work. [Fix design](https://github.com/deadhedd/en-croissant/blob/fix/chesscom-daily-sync/DAILY-SYNC-FIX.md). |
| 1 | Annotation font colors | Confirmed first-session friction: distinguish unaided self-analysis from engine-assisted analysis, including within a single move comment. Related upstream [#282](https://github.com/franciscoBSalgueiro/en-croissant/issues/282). Scope and acceptance criteria below; discuss with maintainer before implementing. |
| 1 (follow-up) | Manual self-analysis workflow | Discovery. Continue using the current app to review completed games without engine hints and identify further workflow gaps. |
| 2 | Categorize recurring mistakes | Discovery. Explore user-authored error categories and later filtering; avoid changing existing PGN semantics or replacing personal analysis with engine judgments. |
| 3 | Personal-game puzzles | Existing requests [#432](https://github.com/franciscoBSalgueiro/en-croissant/issues/432), [#686](https://github.com/franciscoBSalgueiro/en-croissant/issues/686). Check active PRs and align with maintainers before implementation. |
| 4 | Woodpecker-style repeated puzzle sets | Existing request [#453](https://github.com/franciscoBSalgueiro/en-croissant/issues/453). Evaluate existing puzzle training and any current work before proposing fixed-set repeat cycles. |
| Watch | Pawn structure similarity search | Existing [#960](https://github.com/franciscoBSalgueiro/en-croissant/issues/960), open unmerged [PR #1044](https://github.com/franciscoBSalgueiro/en-croissant/pull/1044). Avoid duplicate implementation. |
| Watch | Strategic motif classification and position insights | Existing [#961](https://github.com/franciscoBSalgueiro/en-croissant/issues/961), [#963](https://github.com/franciscoBSalgueiro/en-croissant/issues/963), open unmerged [PR #1041](https://github.com/franciscoBSalgueiro/en-croissant/pull/1041). |
| Watch | Player reports / opponent preparation | Existing [#964](https://github.com/franciscoBSalgueiro/en-croissant/issues/964), open unmerged [PR #1042](https://github.com/franciscoBSalgueiro/en-croissant/pull/1042). |
| Watch | Model games and players by position | Existing [#959](https://github.com/franciscoBSalgueiro/en-croissant/issues/959), open unmerged [PR #1045](https://github.com/franciscoBSalgueiro/en-croissant/pull/1045). |

All issue/PR states above are a point-in-time check, not a guarantee of acceptance or a complete upstream audit. No upstream issue or PR has been posted as part of this setup.

## First contribution candidate: annotation font colors

**Observed need:** When manually analyzing a completed game, users need to visually distinguish their original, unaided thoughts from later engine-assisted conclusions. Current annotation editor offers bold, italic, underline, strike, headings, lists and links but no foreground color control.

**Existing upstream request:** [#282 — Color-coding for variations and comments](https://github.com/franciscoBSalgueiro/en-croissant/issues/282) is open. Its author proposed special PGN comment markers for semantic comment/branch categories and editor controls. The current request is narrower: foreground color on annotation text, not move or branch colors. No directly matching PR surfaced in the initial targeted search. Discuss scope and acceptable persistence format on the existing issue before implementing rather than opening a duplicate.

**Proposed minimal scope** (subject to user and maintainer review):

- A text-color control in the existing rich-text annotation toolbar; apply it to selected text or subsequently typed text, with a default/reset option.
- Preserve differently colored passages in a single move comment to support comparison of independent and assisted analysis.
- Default palette should remain legible in light and dark themes; exact colors are user-selectable rather than hard-coded to one workflow.
- Display colors consistently both in the editor and in game notation; retain normal formatting and avoid changing existing move/glyph colors.
- Preserve the text and coloring across navigation, save/reopen, Markdown source/rich mode transitions, and application PGN export/reimport. Other PGN readers must still receive legible comment text even if they ignore the styling; document the compatibility limits.
- Validate and sanitize any supported color markup; do not enable arbitrary HTML or styles. Existing uncolored comments must remain unchanged.

**Implementation investigation:** `src/components/panels/annotation/AnnotationEditor.tsx` uses Tiptap with Markdown serialization; `src/components/common/Comment.tsx` renders Markdown comments. Investigate the Markdown extensions and sanitizer, and PGN/database round-trip storage before selecting a format. Color is not a standard Markdown or PGN text feature, so persistence is a design requirement rather than just a toolbar change. Add focused tests for selected text, reset, mixed colors, theme contrast, and round-tripping.

No implementation or upstream outreach yet.

## First milestone: manual review pilot

Use the released application for at least a few completed games before choosing implementation scope.

1. Import a completed game.
2. With engine and evaluation hints off, annotate recollections and candidate moves.
3. Analyze independently using branches and mark critical positions.
4. Only afterward enable the engine to verify conclusions while retaining original notes.
5. Save, reopen, and export the game; verify the annotations and variations survive.
6. Record friction points, reproducible steps, and any missing capability.

Potential improvement (not yet approved or confirmed necessary): a lightweight self-analysis workflow with explicit reflection, independent analysis, and verification stages; move-linked notes and a game-level lesson; optional tags for recurrent mistakes. Existing analysis and storage should be reused wherever possible. Avoid engine hints before the verification phase. Keep the first proposal narrow enough to test and review independently.

## Definition of ready for first contribution

- Demonstrated problem in the current application.
- Existing issues and PRs checked.
- Proposed scope and acceptance tests documented.
- Maintainer feedback considered for feature work.
- Fresh feature branch from upstream-aligned master.
