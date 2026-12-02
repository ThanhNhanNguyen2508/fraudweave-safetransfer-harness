# T-41 implementation brief: `st-policy-0.3` (Opus → Sonnet, D-083)

> 02/12/2026. Written by Opus for the Sonnet implementer. Normative policy: `SPEC.md` §4b (frozen 4b.1–4b.6, D-110) + §4b.7 clarifications (D-111). Frozen ground truth: REPO `contracts/fixtures/eval_v03/` (118 cases, D-111). **Do not edit anything in `contracts/fixtures/eval_v03/` or `contracts/fixtures/eval/`**: they are frozen data. If a frozen label looks wrong, stop and report it; never change labels or acceptance criteria to make tests pass.

REPO = `C:\Users\Dell\Downloads\MomoTechDay\Implements\FraudWaveAI\safetransfer` (all `uv run` commands run here). Git root = parent `FraudWaveAI`. Never run `git add/commit/push/stash` or `gh`. Do not edit `discord/` or `guardian/`. Never read or print `.env` or secrets. **Never call the real Casso API**: tests and the eval use `MockAccountLookup` only; do not wire Casso into any router.

## 1. Scope (exactly this)

### 1.1 `src/fraudweave/safetransfer/policy.py` → `st-policy-0.3`
- `POLICY_VERSION = "st-policy-0.3"`. Update the module docstring table.
- `PolicyInput` new fields (validated in `__post_init__` like the existing ones):
  - `historical_verified: int = 0` (≥ 0)
  - `screening_state: Literal["absent", "valid", "invalid"] = "absent"`
  - `lookup_status: Literal[<every T-40 LookupStatus value>, "not_attempted"] = "not_attempted"` (import the T-40 literal; do not duplicate the list).
- Derived (not an input): `claim_absent = org_claim == "none" and group_claim == "none" and claimed_role is None and screening_state == "absent"`.
- `decide()` first-match table, SPEC §4b.3 + §4b.7:
  1. C2/C3/C6 → red, contradictions as 0.2 (incl. C5 if active verified).
  2. claim confirmed + active verified → amber `registry_conflict` (no `matches_*`, P4).
  3. active verified → red C5.
  3b. `historical_verified ≥ 1` → amber `historical_fraud_report` + `matches_official_account` if the org claim is confirmed + `matches_declared_account` if `match_declared` and the claim is confirmed. **No** lower-rule reasons (P2).
  4. claim confirmed → green, reasons as 0.2.
  5. unverified / `org_not_in_registry` → amber as 0.2.
  5b. `claim_absent and lookup_status == "ok"` → green `no_known_risk`.
  6. grey `no_data` + `account_lookup_invalid` if `lookup_status == "account_invalid"`, + `account_lookup_failed` if in {`timeout`, `quota_exhausted`, `unavailable`, `auth_error`}. No lookup reason for any other status or for rules 1–5b.
  - `screening_expired` is appended by the policy (not the service any more) whenever `screening_state == "invalid"`, for every verdict (P1: red verdicts otherwise have no reason codes).
- Keep `decide` pure (no I/O, no clock).

### 1.2 `src/fraudweave/common/reasons.py`
- Add the four reason codes with the exact Vietnamese copy of SPEC §4b.4: `historical_fraud_report`, `no_known_risk`, `account_lookup_invalid` ("Không xác nhận được thông tin tài khoản. Vui lòng kiểm tra lại số tài khoản và ngân hàng."), `account_lookup_failed`.
- Green labels: rule 4 keeps the 0.2 label; rule 5b label "Xanh: chưa phát hiện dấu hiệu lừa đảo" with main sentence "Chưa phát hiện dấu hiệu lừa đảo. Không tìm thấy cảnh báo trong các nguồn dữ liệu đã kiểm tra."; disclaimer for every green: "Kết quả không đảm bảo giao dịch an toàn tuyệt đối. Vui lòng kiểm tra người nhận trước khi chuyển tiền." Forbidden phrases stay forbidden ("Tài khoản an toàn", "Đã xác nhận không lừa đảo"); keep/extend the existing copy tests. Put these where the existing verdict labels live (find them); the `/web` page wiring of the new copy is T-42, not now.

### 1.3 Evidence history (`evidence/lifecycle.py`, `evidence/repository.py`, `storage/models.py`, migration)
- `HISTORY_WINDOW = timedelta(days=730)` in `lifecycle.py` (D-110: fixed 730 days).
- Migration `migrations/versions/0002_evidence_verified_history.py`: add nullable `verified_history_until TIMESTAMPTZ` to `evidence`; downgrade drops it. Model updated; the existing migration drift test must pass. **Only this column** (provenance columns are deferred to T-43; say so in the migration docstring).
- `EvidenceLookup` gains `historical_verified: int`. A row counts once when: indicator is the account, status is not `retracted`, scope rule as for active evidence (live: `is_synthetic = false`), and either (`status = verified` and `expires_at <= now < expires_at + 730d`) or (`verified_history_until` is not null and `verified_history_until <= now < verified_history_until + 730d`) — but a row that is active verified right now is not historical. `simulation` is never historical. Active-evidence results (`verified`, `unverified`, `records`, `evidence_summary`) are unchanged (P2: response evidence stays per current contract; historical rows are not added to `evidence`).
- Revive fix in `evidence/ingestion.py` `_merge` (the expired-row reset branch): before resetting an expired row whose status is `verified`, set `verified_history_until = max(existing or old expires_at, old expires_at)`. Everything else in the reset stays. A low-trust report must never extend a verified row's `expires_at`, never revive `retracted`. Add regression tests for all three on Postgres.

### 1.4 Claim and service
- `safetransfer/claim_providers.py`: replace `ResolvedClaim.screening_expired: bool` by `screening_state: Literal["absent","valid","invalid"]`. `resolve_claim`: no/blank id → absent; cache hit → valid (context wins over `claim_context`, P5); otherwise invalid and the request's own `claim_context` is resolved (P6). Keep `SCREENING_EXPIRED` constant for the reason code.
- `safetransfer/service.py`: `assess(request, request_id, *, account_lookup: AccountLookup | None = None, lookup_client: str | None = None)`.
  - `None` (the `/v1` router, and `/web` until T-42) → `lookup_status = "not_attempted"`.
  - With a provider: after normalisation and **before** opening the DB session, call it once, unless the request is `mode = live` and the account is in the synthetic `999000` range (then `not_attempted`). Get the raw account digits only in memory (manual: normalised `account_no`; QR: the existing `vietqr_account_number`). Never log/store the digits or any name. The result's status feeds `PolicyInput.lookup_status`. A lookup exception must not turn into a verdict change other than `lookup_status = "unavailable"`.
  - Feed `historical_verified` and `screening_state`. Remove the service-level `screening_expired` append (the policy does it).
  - Do not add response fields; do not expose holder names (T-42). Response `policy_version` comes from the decision.
- Routers: no wiring change (`/v1` passes no provider; `/web` unchanged until T-42).

### 1.5 Supplemental eval runner (service level)
- New `src/fraudweave/eval/supplemental.py` (+ `scripts/run_eval_v03.py`):
  - Load `contracts/fixtures/eval_v03/`; verify every file hash in `FREEZE.json` and refuse on mismatch; refuse if `POLICY_VERSION != FREEZE.policy_version`.
  - DB guard as the 0.2 runner (only a `_test` database; refuse a database with data).
  - Build the world: orgs/groups/official/declared accounts with `is_synthetic` from `world.json` (keys via the configured HMAC key, masked display only); name-inquiry mock from `world.name_inquiry_mock`.
  - Per case: remove all evidence, insert the case evidence (each item its own distinct `scam_type` so the dedup key never collides; `retracted: true` → `status = retracted`; given `expires_at`; `is_synthetic` from the item); screening cache state (`valid` → put context for the request's mode; `other_mode` → put for the other mode; `expired` → put with a clock 31 minutes before; `unknown`/`evicted`/`malformed` → nothing); channel/scope mapping: `v1` uses `v1_mode`; `web` maps `web_test_session` true → `mode=demo`, false → `mode=live`, and the form claim → `ClaimContext(source="user_declared", ...)`; lookup: `web` → `MockAccountLookup` returning `lookup_provider_would_return` (null → no provider), `v1` → no provider. Fixed clock = `evaluation_instant`.
  - Call `TransferRiskService.assess` directly; a 422 (`ApiError`/normalisation error) maps to `error_code`. Compare the 7 fields (`http_status`, `verdict`, `recommended_action`, `error_code`, sorted `contradiction_codes`, sorted `reason_codes`, `rule` is label-only: derive nothing from it). Report: matches, mismatches with ids, false greens (expected non-green, got green). Never writes fixture files. Output starts with the synthetic/AI-assisted warning like `run_eval.py`.
  - The web channel is exercised at service level only; HTTP `/web` coverage is T-42 (state this in the module docstring).

### 1.6 Baseline 0.2 (keep it intact)
- Snapshot revision 2: `contracts/fixtures/eval_history/r2-d071/` with byte copies of `contracts/fixtures/eval/labels.json` and `FREEZE.json` plus a short `baseline-report.md` (165/165, 0 false green on `st-policy-0.2`, T-33; no harness paths). Extend `test_eval_history.py` so the snapshot must equal the live 0.2 files.
- The 0.2 runner keeps refusing a different policy (existing guard). Tests that ran the 0.2 set against the live policy must change to: (a) assert the guard refuses (FreezeError) now that the policy is 0.3; (b) a Postgres **drift test** that runs the 165 cases through the same HTTP path with the version guard bypassed only inside the test (explicit parameter, never the default, never in the script) and asserts the changed set is exactly the intended one: EV-017, EV-157 (green → amber `historical_fraud_report`), EV-076, EV-088 (grey → amber), plus EV-113, EV-114, EV-121 (no longer 422 since T-39). If the drift set differs, stop and report; do not adjust.

### 1.7 Tests (write with or before code)
- `tests/unit/test_policy.py`: every rule, P1–P9, `claim_absent` truth table, lookup reason mapping, exhaustive invariants of SPEC §4b.5 (extend the 0.2 exhaustive loop with `historical_verified ∈ {0,1}`, `screening_state` ×3, `lookup_status` ∈ {not_attempted, ok, account_invalid, timeout, unsupported_bank}); "no green without rule 4 or 5b", "lookup never changes rules 1–5", "lookup False ⇒ same verdict as the 0.2 table except 3b".
- Boundary unit tests for the history window (SPEC §4b.5 table) for `mod_confirmed` and `public_warning`, on Postgres via the repository.
- Service tests: `/v1` never `no_known_risk`; synthetic range + live → lookup not called (spy provider); lookup exception → `unavailable`, no crash; privacy (no digits/name in logs, caplog).
- 503 regression: DB failure after a successful mock lookup → 503, no verdict.
- `tests/golden/test_eval_v03.py` (Postgres): 118/118 match, 0 false green. Unit (no DB): freeze hash check refuses a modified file.
- Update tests that hard-code `"st-policy-0.2"` for the live policy to use `POLICY_VERSION` (never the eval 0.2 fixtures/history, which stay 0.2). The 12 golden transfer cases must still pass unchanged.
- `contracts/openapi.json`: run `uv run python scripts/export_openapi.py --check`; if it fails only because of example text, regenerate and report why.
- REPO `contracts/CONTRACT_STATUS.md`: add one line under K03/K04 history: `st-policy-0.3` additive reason codes (D-110, D-111).

## 2. Commands (run sequentially, nothing in parallel)
- Non-DB: `uv run pytest -q -W error --basetemp "<scratch>"` with `FW_TEST_DATABASE_URL` unset.
- Postgres (sandbox only, throwaway secrets): `source "C:/Users/Dell/Downloads/MomoTechDay/Implements/Test-for-agent/2026-12-02-fresh-clone/sandbox-env.sh"` (never print its values) then run the DB-marked/golden subsets and finally the full suite with `-W error`. That DB is the agent's sandbox (`localhost:55432`), not TV3's demo DB on 5432: never point anything at 5432.
- `uv run ruff check .`, `uv run ruff format --check .`.

## 3. Forbidden
- No scope beyond §1 (no T-42 web wiring, no T-43 provenance columns, no Casso wiring).
- No new dependency. No edits to frozen fixture dirs. No real account data. Synthetic ranges only (`999000`, `999100`).
- Do not mark the task done; Opus reviews and verifies, TV3 accepts.

## 4. Report back
Files changed/added, test counts (non-DB and Postgres, exact output tail), ruff, OpenAPI check, the eval_v03 result (match count, mismatches), the 0.2 drift set, anything you could not do and why.
