# Chess.com Daily game synchronization repair

Status: investigation complete for the reported cutoff defect; implementation and validation pending.
Base: upstream `master` / `2da2fc53b38d4f969f68309bbc09f9fcf374040d`.

## Problem

A Windows user with an existing Chess.com personal database reports that a newly completed Daily game does not appear after pressing Download Games. The account card shows 232 of 238 games. The aggregate discrepancy alone is not proof that all six games are missing (stats and archive scopes can differ). The Daily-game symptom matches upstream [#1059](https://github.com/franciscoBSalgueiro/en-croissant/issues/1059) and its duplicate [#1075](https://github.com/franciscoBSalgueiro/en-croissant/issues/1075). No matching active fix appeared in the targeted PR searches. Verify latest upstream status before coding.

## Verified source path

1. `src/components/home/AccountCard.tsx` reads the latest local game's UTC date/time, derived from its stored start timestamp.
2. `src/utils/chess.com/api.tsx` downloads monthly archives based on that timestamp and generates a temporary PGN. Chess.com archives games according to their completion month, and the JSON response includes `end_time` and a unique game `url`.
3. `src-tauri/src/db/pgn.rs` discards parsed games with timestamps <= the cutoff in `PgnProcessor::end_game_inner`. These timestamps are built from UTCDate/UTCTime (start), with Date/Time fallback. Thus a game started before the previous cutoff and completed later can be fetched but silently discarded forever.
4. The existing DuckDB schema in `src-tauri/src/db/init-database.sql` does not contain a source game ID. The PGN parser currently ignores the Link header. Generic duplicate removal compares annotations and move data as well as metadata; an annotated version therefore cannot reliably be recognized as an already imported source game.
5. Separate robustness issue observed during inspection: the Chess.com download routine does not await its file truncate or append calls, and returns normally on invalid archive data. This can result in a conversion of an incomplete PGN or a silent failure. Address this within the synchronization repair and cover it with tests.

## Proposed behavior

Use a **Chess.com-specific source identity and idempotent import**, not a global change to PGN timestamp semantics. Preserve normal Date/UTCDate information for display and export.

- Treat the stable Chess.com game URL / normalized game ID as the primary identity, not the start timestamp, the end timestamp alone, the PGN text, or mutable annotations.
- Persist source identities durably, associated with the imported database game, preferably in the same DuckDB transaction as the insertion. Existing edited games must never be replaced by archive copies.
- Use archive completion month / end_time for efficient incremental retrieval, with a conservative overlap. Store progress only after the successful import; retry and interruption must be safe. Plan for late archive publication and a backfill of previously skipped games, including past months; no fresh install or database deletion required.
- Evaluate a full, explicit first backfill or repair scan of archived games for existing local databases. Avoid making every ordinary incremental sync unnecessarily re-download the full history.
- Legacy account DBs lack source IDs. Reconcile archive games to existing rows conservatively, using original immutable metadata (players, start date/time, time control, result, initial position and mainline moves where available), and attach a source identity only when the match is unambiguous. Ignore changes to comments/variations for matching. Do not silently collapse distinct games or modify ambiguous rows. Document/report ambiguous cases; never guess that a missing or edited game is a duplicate. Explicitly test legacy annotations and multiple games of the same time/date.
- Keep source IDs separate from user-editable PGN headers unless upstream prefers a dedicated preserved header and migration. Do not substitute completion time into the normal PGN start-date fields.
- Await every file write before conversion; reject failed/malformed archive responses and avoid treating partial fetches as successful syncs. Ensure busy/progress state clears on all outcomes and expose useful error feedback.
- Preserve all existing games, annotations, variations, and game IDs. No blanket duplicate deletion, account deletion, or destructive database rebuild.
- Limit the fix to Chess.com account synchronization; Lichess and generic PGN import/export should keep existing behavior. Investigate Lichess correspondence separately if warranted.

## Acceptance tests

Use deterministic fixture archives and temporary DuckDB databases, not live Chess.com requests as the sole verification.

1. Existing game started Dec 30 and imported. Another Daily game started Dec 20 but completed Dec 31; after sync the latter is inserted even though its start precedes the most recent local game.
2. Re-run the same archive: game counts, IDs, existing comments, variants and user edits remain unchanged.
3. Two distinct source URLs with equivalent or very similar metadata are not collapsed into one game.
4. Existing account missing games from older archive months: backfill adds missing games without duplicating known games or overwriting annotations.
5. Newly completed rapid/blitz and Daily games all import; multiple games in the same month and same second are handled by source IDs.
6. Account with no database imports successfully and creates identities; existing database upgrades without losing games.
7. Simulated failed month fetch or file write leaves the previously committed database and watermark intact; retry works.
8. Interruption between batch stages cannot mark an uncommitted game as imported or cause duplicates.
9. Validate standard PGN import/export, Lichess paths, and existing database conversion/maintenance tests.
10. Run upstream formatting, lint, frontend unit tests and Rust unit/integration tests plus a Windows build. Test with a backed-up copy of an affected personal database before any install on live data.

## Contribution workflow

- Keep changes on this branch; split implementation into focused commits.
- Discuss source-identity persistence and legacy backfill approach with upstream in #1059 before submitting a PR; do not open a duplicate issue.
- Follow CONTRIBUTING.md, provide the regression fixture, explain how migrations preserve user work, and disclose test limitations.
- This document is an engineering proposal, not a completed fix. No upstream communication or application changes have been made.
