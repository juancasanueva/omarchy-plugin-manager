# Refused snapshots: readable limit refusal and no retained download (issue #27 follow-ups)
Follow-ups the reporter raised on #27 after v1.11.7. `tree()` refuses with a bare `Snapshot exceeds limits`, and a transaction refused before vetting keeps its whole fetched `checkout/` (~105 MiB each attempt).
Branch `fix/refused-snapshot-cleanup`. Limits themselves are unchanged (D1).

## Specs
- S1: "If these limits are intentional, the refusal could name which one was hit and the actual numbers, since `Snapshot exceeds limits` doesn't say what to change." The refusal names every exceeded limit (file count, total size, per-file size) with the actual value and the limit, within the 200-character reason cap, printable ASCII.
- S2: "the refused transactions keep the whole fetched snapshot: each of my two attempts left a ~105 MiB `checkout/` in `plugin-manager-updates/txn-*`. Only partial `tmp_*` packs are cleaned up now, not completed ones." A transaction refused before `prepared.json` exists deletes its staged `checkout/` and `history/`; `request.json` and `refused.json` stay. A refused update then reports `"backup": ""`. A refusal after vetting (prepared) keeps its staged checkout as before.

## Tasks
- T1 (S1) readable snapshot-limit refusal in `tree()`, README, tests. Route: inline. Commit: fa816bf.
- T2 (S2) drop the unvetted stage of a refused transaction, README, tests. Route: inline. Risk: item 1 (deletes files under the user's config). Commit: 85d551b; review fix 2d41a44.

## Log
- L1 (user, 2026-12-10): "fix the follow ups"
- L2: the follow-ups, quoted from ericsandu on #27 (2026-12-10 15:20 UTC): "The transaction is now refused with `Snapshot exceeds limits` by the tree check in `tree()`, and the plugin exceeds all three limits ... If these limits are intentional, the refusal could name which one was hit and the actual numbers, since `Snapshot exceeds limits` doesn't say what to change. Also, the refused transactions keep the whole fetched snapshot: each of my two attempts left a ~105 MiB `checkout/` in `plugin-manager-updates/txn-*`. Only partial `tmp_*` packs are cleaned up now, not completed ones."
- L3 D1: the limits stay (8 MiB per file, 16 MiB total, at most 1000 files): raising them is a security decision the user did not make; S1 asks only for a readable refusal. Scope of S2: only unvetted staging is deleted, because a refusal after `prepared.json` (the install race) keeps its checkout by documented design and tests.
- L4 T1: RED observed, 4 new refusal tests failing on the bare `Snapshot exceeds limits`; the at-limit test (1000 files after L7, 16 MiB total, one exactly 8 MiB file installs) passed before and after. GREEN; pinned_update + update_data 191/191. Committed fa816bf.
- L5 T2: RED observed, 8 failures (checkout/history still present, refused update named a backup path); the install-race test (refused after vetting keeps checkout) passed throughout. GREEN on the focused set (11). The new anchor test fails with FileNotFoundError when `check_anchors()` is removed from `drop_unvetted_stage`, so it guards the identity recheck.
- L6 T2 full checks: pinned_update + update_data 192/192, Node 473/473.
- L7 native review review-8676f493ae4e71df (base f7c8099, 193 lines, tier high) stopped escalated, unknown_causality, finding R3-file-count-limit-tightened: correct. The old `len(tree) < 1000` ran before each insert, so it allowed 1000 files; T1 had tightened it to 999. Fixed: MAX_TREE_ENTRIES = 1000, tests and README restored to 1000. Also applied non-blocking R3/R4-001 (backup cleared before deletion starts), R2-001 (fetch_bounded docstring: partial-pack drop is the fallback), R3-mib-format-precision (fixed-point MiB). R4-002 (journal marker when cleanup is skipped) left as a follow-up: it changes the journal format.
- L8 review fix checks: focused 12/12; pinned_update + update_data 192/192; Node 473/473. Differential vs df2cdc2 tree() at 1000/1001 files, 8 MiB/8 MiB+1 file, 16 MiB/16 MiB+1 total: identical accept/refuse.
- L9 native review review-a777a77f2da970fa (base f7c8099..2d41a44, 4 lenses) approved, acknowledged, authority burned. Advisory follow-ups (non-blocking): R2-at-limit-fixture-arithmetic, R3-backup-cleared-on-silent-cleanup-failure, R3-internal-error-stage-dropped, R3-limit-refusal-precedence-changed, R4-silent-cleanup-skip-and-cleared-backup, R4-tree-dict-unbounded-past-limit. The earlier lineage review-8676f493ae4e71df stays escalated (terminal) on the pre-fix candidate.
- L10 independent gentle-ai-verify: S1 PASS (14 differential cases vs df2cdc2, 0 mismatches; reasons printable ASCII, worst case 165 chars), S2 PASS (8 probes: symlinks never followed, anchor mismatch deletes nothing, partial failure keeps the reason, published path untouched, bulk authorization after prepare keeps checkout). Advisory: a failed checkout rmtree skips history too; same-user TOCTOU between check_anchors and rmtree is within the documented threat model.

- L11 whole-branch review review-73290c30fdf4ee70 (base df2cdc2, 4 lenses) approved, acknowledged, authority burned; its advisories repeat L9's plus R2-record-refusal-hides-deletion, R2-refused-history-ambiguous-wording, R3-cleanup-failure-path-untested, R4-internal-error-evidence-dropped (follow-ups) and R2-task-log-self-contradicting-uncommitted-note (fixed in the release commit).
- L12 user (2026-12-10): "release v1.11.8". Release commit `chore(release): v1.11.8` bumps manifest.json; master fast-forwards to it; annotated tag, GitHub release, new [Verify] issue at the release commit, reply on #27.

## Next step
Publish v1.11.8, then watch the new [Verify] issue and #27.
