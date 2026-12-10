# Large-history plugins: 128 MiB RLIMIT_FSIZE kills git index-pack (issue #27)

## Objective
Plugins whose git history outgrows 128 MiB install and update through the manager; any remaining size failure is reported clearly, leaves no core dump, and leaves no partial pack behind.

## Problem
- `Updater.run` caps every file a subprocess writes at `MAX_DISK` (128 MiB) through `RLIMIT_FSIZE` (`helpers/pinned_update.py:951`).
- `fetch` always uses `--depth=256` (`:1525`), so the pack carries every blob revision of up to 256 commits. `misternegative21/omarchy-undercover` (~174 MB) gets `index-pack` killed with SIGXFSZ.
- The refusal reads `Command failed: git`; SIGXFSZ dumps core (crash notification); `tmp_pack_*` stays in the refused transaction, which cleanup never removes.

## Why
Large-history plugins cannot be installed or updated at all; the only workaround skips verification.

## Scope (authorized 2026-12-10: "go ahead with all five")
1. Installs fetch the target with `--depth=1`.
2. Updates prove ancestry in a separate throwaway repo `txn-*/history` fetched with `--filter=tree:0 --depth=256` (commits only); the staged checkout fetches the installed base and the target with `--depth=1`. Lazy fetching is disabled (`GIT_NO_LAZY_FETCH=1`).
3. Subprocesses get `RLIMIT_CORE=0`.
4. A SIGXFSZ exit becomes a readable refusal naming the limit.
5. A refused, unpublished transaction drops `tmp_*` files from its repos' `objects/pack`.
Plus README and tests. No change to verification, limits, or catalog logic.

## Constraints
- A partial clone must never be published: `local_metadata` refuses `extensions` and `repositoryformatversion != 0`, so the next update of that plugin would refuse. Only the throwaway `history` repo is filtered.
- Cleanup must accept the new top-level `history` directory.
- Reasons stay static printable ASCII.

## Tasks
- [x] T1: Fetch shapes (items 1, 2) and the cleanup layout. Tests first.
- [x] T2: `RLIMIT_CORE=0` and the SIGXFSZ reason (items 3, 4). Tests first.
- [x] T3: Drop partial packs when a fetch fails (item 5), in `fetch_bounded`, so install and update refusals both get it. Tests first.
- [x] T3b (found while testing): `maintenance.auto=false`, `gc.auto=0` for every git call. Tests first.
- [x] T4: README: published checkout depth, ancestry proof, layout, size refusal.
- [x] T4b: Review follow-ups: ignore SIGXFSZ, SHA guard first, pin history origin, per-entry sweep. Tests first.
- [x] T5: Full suites green; work-unit commits on `fix/large-history-fetch`.
- [x] T6: Third-review cleanup (authorized 2026-12-10: "yes, clean these"): EFBIG wording, a beyond-window refusal test that proves GIT_NO_LAZY_FETCH is honoured, an update-shaped limit test, one `shape` tuple naming, cleanup out of `require()`, a shared `full_sha`, `to_close`.

## Acceptance criteria
- With `MAX_DISK` lowered below the history pack size but above one snapshot, install and update succeed and cleanup removes both transactions.
- Divergence and missing ancestry still refuse.
- A fetch stopped by the file limit refuses with a message naming the limit; children ignore SIGXFSZ and report `ulimit -c` 0; no `tmp_*` remains in a refused transaction.

## Checks
- TDD mode: on (source: user global instructions, as in earlier features).
- Runners: `python3 -m unittest discover -s test -p 'test_*.py'`; `node --test test/*.test.mjs`.

## Progress
- 2026-12-10: document created on branch `fix/large-history-fetch` off master 3123f7c (v1.11.6). Experiment: a `tree:0` depth-256 fetch holds 12K of objects, proves ancestry (exit 0) and refuses a diverged commit (exit 128).

- 2026-12-10 RED: the fixture fetches by shape, so the old single depth-256 fetch failed the ancestry check in update tests; the size kill read `Command failed: git`; `GIT_NO_LAZY_FETCH` was missing.
- 2026-12-10 finding: the top-level git exits 128 (`fetch-pack: invalid index-pack output`), not -25; only index-pack dies of SIGXFSZ. The partial pack at MAX_DISK is the evidence, so `fetch_bounded` detects it and drops `tmp_*`. `run()` also maps a direct SIGXFSZ exit.
- 2026-12-10 finding: `git fetch` spawns `git maintenance run --auto --detach`, which merged the stage's two packs while `vet_stage` scanned them (`FileNotFoundError` on a pack .idx, 2 in 3 suite runs). Detached maintenance also escapes `killpg` and the limits. Fixed with `-c maintenance.auto=false -c gc.auto=0`; RED pinned in the transport contract test.
- 2026-12-10 GREEN: `test.test_pinned_update` 123/123, four runs in a row. Full Python: 223 run, 4 failures, all QML UI tests that fail on master too (`test_timer_edge_scroll_and_drop_gap` is known flaky; popup_controls x2, tab_focus). Node 473/473.
- 2026-12-10 RDD: assess = high (`process_boundary`), so review is due.

- 2026-12-10 review lineage review-da6076d579503ac7 (risk, resilience, reliability): approved and acknowledged, with 7 advisory findings. Acted on: (a) RLIMIT_CORE=0 does not stop systemd-coredump with a piped core_pattern (verified: dd still logged a SIGXFSZ coredump), so children now ignore SIGXFSZ, the write fails with EFBIG, and the pack stops at exactly MAX_DISK, so detection holds; the run()-level SIGXFSZ mapping is dead and was removed. (b) The SHA guard for target and expectedLocalHead now runs before open_stage. (c) The history repo origin is pinned in a test. (d) The partial-pack sweep handles errors per entry. Declined: removing history/ after the proof (downgrade-cleanup hazard; noted for release notes instead).
- 2026-12-10 follow-up RED then GREEN: pinned_update 124/124 (2 runs); full Python 224 run, only pre-existing QML UI failures; Node 473/473; no new coredump records.

- 2026-12-10 follow-up review lineage review-564c855997dfa3c2: approved and acknowledged, with 3 advisory findings (downgrade cleanup hazard, which goes in the release notes; no test yet for a base beyond the 256-commit window; SIGXFSZ is ignored for every child, which is low impact because the other children write to pipes).
- 2026-12-10 commits: 892e626 `fix(update): keep git's automatic maintenance out of transactions` (T3b; pinned_update 121/121 on its own); the next commit holds T1-T4b and this document.

- 2026-12-10 third review review-72e335ba450833b7 (4 lenses) over the committed range: approved and acknowledged.
- 2026-12-10 T6: new tests `test_an_update_stopped_at_the_file_limit_refuses_readably_in_both_repositories` and `test_an_installed_commit_outside_the_window_refuses_without_lazy_fetching`. The second fails when GIT_NO_LAZY_FETCH is removed from the helper's env (`True != False`: the old commit was downloaded). Without the variable git exits 1, not 128, because it downloads the missing commit and then cannot reach it across the shallow cut, so the test asserts the download. pinned_update 126/126 (2 runs); full Python 226 run, only the pre-existing QML UI failures; Node 473/473.
- 2026-12-10 T6 committed as 460503e. Assess `--base-ref 925b667 --committed-only`: risk high, review_due false (`already_reviewed`). Spot check: pinned_update 126/126, Node 473/473.
- 2026-12-10 user authorized publishing ("yes"): release v1.11.7, Verify request, reply on #27. Verify #16814 was already closed as verified for v1.11.6, so v1.11.7 gets a new [Verify] issue. Release commit `chore(release): v1.11.7` bumps manifest.json; master fast-forwards to it.
- 2026-12-10 published: master fast-forwarded and pushed to df2cdc241d08b42e02a982bfcce0fe9cd84af1c7; annotated tag v1.11.7 peels to it; release https://github.com/juancasanueva/omarchy-plugin-manager/releases/tag/v1.11.7 (non-draft, latest, with the downgrade note). New Verify https://github.com/omacom/omarchy-plugin-marketplace/issues/17800 targets df2cdc2. Reply on #27: issuecomment-7590558823; the issue stays open until the reporter confirms.

## Next step
Done. Watch #17800 for maintainer findings (reply within 7 days) and #27 for the reporter's confirmation. This log entry is uncommitted on purpose: a push to master would need a Verify retarget.
