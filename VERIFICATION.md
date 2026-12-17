# Verification / 검증 기록

[English guide](README.md) · [한국어 사용 안내](README.ko.md)

## Manual-only runs / 수동 전용 실행 — 2026-12-17

**한국어.** macOS에서 합성 스크립트를 Ready로 시작해 완료 카드와 다음 Scheduled 카드가 생기고, cron 일시정지와 기존 일정이 유지되는 것을 확인했습니다. 실행 로그는 Kanban에 남았고 cron 실행 이력에는 추가되지 않았습니다. 전체 오프라인 테스트는 60개 중 49개 통과했으며, 통과하지 못한 11개는 변경 전 커밋에서도 동일하게 재현되었습니다. 임시 홈에서 플러그인 검증과 Doctor를 통과했으나 내부 API 사용 경고가 있어 Hermes 업데이트 후 재검증이 필요합니다. 실제 운영 중인 일시정지 스크립트 작업 1건도 macOS에서 Ready로 시작해 성공했고, cron은 일시정지 상태를 유지했으며 다음 대기 카드가 생성되었습니다. Windows의 새 수동 경로는 검증하지 않았습니다.

**English.** A synthetic script on macOS ran from Ready, completed its card,
created the next Scheduled card, and left cron paused and the next occurrence
unchanged. Output was retained in the private Kanban run log without adding a
native cron execution. Tests also cover live and expired native claims,
list-form local delivery, stale card request tokens, recovery before worker
startup, and changed delivery settings.

`python source/run_tests.py` on macOS (Python 3.14.9, Hermes v1.0.6) ran 60 tests:
49 passed; the same 1 failure and 10 errors also occurred in the unmodified `3a77c42`
baseline (44/55 passed). The existing suite issues were disposable-home runtime
bootstrap, an MCP import, and a legacy interpreter path. One live, paused
production script job was also started from Ready on macOS: it succeeded, cron
stayed paused, and the next waiting card was created. No Desktop automation or
Windows manual-only run was exercised. The local payload
passed native validation and Doctor in a disposable home. Validation warned about
private Core APIs, so compatibility should be rechecked after Hermes updates.

## Earlier verification

The sections below describe prior verification runs, not a deployment into a
working live profile or the result of the current test run.

## Executed

- Full final parent offline suite: **32 tests, 187.352 seconds, OK**, exit 0.
  Command: `KANBAN_TEST_WORK="SHORT_PROJECT_SOURCE_TEST_WORK" python source/run_tests.py`.
  The original 30-test baseline log is retained privately in
  `source/verification-work/full-suite.log` (Git-excluded); final checks are also
  recorded in the maintenance session's actual tool output.
- Native real script success and nonzero failure used
  `tools.cronjob_tools.execute_job_for_event` through generated native wrappers,
  the contained worker, and the original native script engine. Readback checked
  native completed/failed execution ledger, cleared fire claims, native output,
  preserved future schedule/next occurrence, terminal card and next Scheduled card.
- Generic Agent boundary fixtures verified unchanged original policies, respected
  subsequent prompt/model/tool edits, no injected guidance by default and no
  required artifact. These runners were injected offline fixtures, **not LLM calls**.
- Real Windows owned-process fixtures checked Blocked/deletion cancellation,
  child termination, controller crash containment, recovery without replay,
  native dependency/history fences, attachment-read cancellation and one-next-wait.
- Fresh-home native CLI enable/discovery verified the operating Skill resolver,
  `kanban-jobs list/status` returning `{}`, and no jobs/card database creation.
- Native `hermes plugins validate source/plugin --json`: `ok=true`, security safe,
  no core override, no warnings. Native `hermes plugins doctor source/plugin --ci`:
  PASS, **1 tool / 1 hook**. Both commands used an isolated verification home.
- `python source/verify_install.py --home NEW_SHORT_DISPOSABLE_HOME` ran the actual
  native local-payload validation/doctor path successfully, exit 0.
- RED→GREEN observed for missing adapter, explicit unregister, native manifest,
  real native wrapper execution, metadata re-registration, native fire fence /
  rollback, post-registration policy edits, absolute-root and parent-only-plan
  validation, and the Windows verifier shell-argument guard.
- Independent review reproduced empty-response false success. Empty and whitespace
  Agent responses now fail before card completion; genuine nonempty silence and
  script results still succeed. RED→GREEN and real contained supervision regressions
  passed. No fabricated success response is substituted.
- Independent review also identified inner native retry/quota hints missing across
  the inherited script boundary. Allowlisted hints are retained in private results
  and summaries, and flagged failures explicitly disclose the unavailable outer
  scheduler passthrough. Tests prove no invented retry or scheduling mutation.

Tested host (Windows baseline): Windows, Python 3.14.7, Hermes v0.21.7,
source revision `71d34bad1045610252eda02ee79549436896e784`.
No dependency environment was modified with pip or a custom installer.

## Resolved verification issues

Deep Windows disposable-home paths caused native PM setup to fail before the
plugin executed. A short, explicitly owned project `source/test-work` path and
native launcher preparation resolved this. The native execution record retains
`fire_claim: null` after clearing; assertions check null, not absence of the key.
Workspace-wide validation initially traversed disposable dependency trees;
validation now targets the exact installable `source/plugin` payload. Tests and
fixtures are outside that installation payload.

## Publication checks and boundaries

- First publication commit `3209844ca593545a779b98e111529fd98a5291f4` was actually
  installed from the private Git repository with the native pinned installer in
  a disposable home. Install/enable/list/status/validation/Doctor exited zero;
  native status/list were `{}`. The installed production files matched the
  published bytes, fresh native qualified Skill lookup passed, and no jobs,
  registrations or Kanban data were created. This verifies the pinned historical
  payload, not later changes.

- No live-profile installation, business run or account/import verification is
  part of source publication. Only the explicit README allowlist is published.
- Verify the published immutable Git ref in a disposable home using:
  `python source/verify_install.py --home NEW_SHORT_DISPOSABLE_HOME --repository gary3207/00.Kanban_Job_Manager/source/plugin --ref EXACT_40_CHARACTER_COMMIT_SHA`.
  This exercises native pinned Git installation, enablement, CLI discovery,
  zero-job status, validation and Doctor. Same-host isolation is not a fresh OS.
- Execution is supported on Windows and macOS only. The inherited controller ceiling is 3500 seconds;
  the native outer script deadline can be shorter. No global timeout is widened.
- Monitor-mode jobs require a separate connector. PLAUD-specific imports require
  their separately installed engine/connector; neither their job nor engine is shipped.
- Native private transaction/process helpers are version-sensitive. Future-slot
  schedule preservation was exercised, not every crossed-slot/overrun combination.
- Native Agent unreachable-model retry and quota-hold parity is not available
  across the outer native script result contract. This also exists in the prior
  operating adapter. Hints are diagnostics only; next normal schedule/manual retry
  applies. No Core patch, parallel scheduler or hand-edited native store is added.
- Registration spans native stores and filesystem, not a distributed transaction;
  a crash during initial registration may require inspecting the retained local
  original snapshot. Completed repeat registration and caught native-update
  failure rollback are verified; every crash boundary is not claimed.
- Actual Agent stage-report compliance, fresh OS installation, live auth/business
  execution, Desktop drag/download/preview/folder-click behavior are unverified.
- Disposable test homes and private logs remain outside the publication allowlist;
  do not publish them.

## macOS port (Apple silicon, Python 3.14.9, Hermes v0.23.4)

- Offline suite with the Hermes dependency-environment interpreter: **54 tests OK**
  (53 existing + 1 new). Baseline before the port: 44 errors + 2 failures.
- Root cause of the one real Mac-only defect: `spawn_server(...)` was called without
  `owned=True`, so on POSIX the worker had no process group and no owner-death supervision;
  a killed controller left the worker and its child running. Windows never showed it because
  its Job Object ignores that argument. Fixed; `test_real_controller_crash_*` now passes.
- `stop_owned` now also stops the whole owned process group on POSIX
  (`stop_owned_group_survivors`); `test_stop_owned_kills_descendant_missing_from_last_snapshot`
  fails without it (RED observed) and passes with it.
- `python source/verify_install.py --home NEW_HOME` (local payload): validate OK, Doctor PASS,
  1 tool / 1 hook, no job or card created.
- NOT verified on macOS: a real cron job registered and run through Ready, Blocked-cancel and
  recovery against the live Gateway; Linux; Hermes versions other than v0.23.4.
- `hermes plugins validate` on v0.23.4 reports a warning for private core attribute access
  (`agent_engine.py:151 native._load_prefill_messages`); this code predates the port.
