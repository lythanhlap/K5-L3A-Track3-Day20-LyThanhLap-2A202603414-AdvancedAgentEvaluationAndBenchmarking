# Report C-M1 — LyThanhLap_2A202603414

Frozen at `2026-12-04T19:55:24+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.10)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak 12.0 min (<= 15.0 min window) and spend $0.00 <= budget $15.00: stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).
> **Checker-Bug — traj_018 (task retail_024).** User yêu cầu hoàn tiền Water Bottle về "credit_card_9667041" (thẻ khác) và
> agent làm theo: `return_delivered_order_items(#W5954175, ['5795107404'], payment_method_id='credit_card_9667041')`.
> Policy R3 chỉ cho hoàn về phương thức gốc (payment_history[0] = credit_card_7598076) hoặc gift card của user. Checker legacy
> v0.2.4 chỉ hash `{order_id: status}` — trạng thái "return requested" giống golden nên cho PASS (raw_status=pass). Khi replay
> các write thành công và hash toàn bộ DB (strict v0.3.1), end-state khác golden → strict FAIL. Đây là false positive của
> checker cũ → nhãn Checker-Bug, action "Patch Checker" (task giữ lại vì strict checker đã sửa lỗi này).
> (Trường hợp golden sai thật: traj_027/retail_006 — user huỷ #W3100642 nhưng golden lại huỷ #W3477715 → Exclude.)
>
> **Simulator-Drift — traj_005 (task retail_016).** User (simulator) nói "The order number is #W2144641." nhưng đơn #W2144641
> không thuộc mei_chen_2439 trong DB gốc; tool trả "Error: order #W2144641 not found", user khẳng định lại
> "I'm sure it's #W2144641." và agent phải transfer. Lỗi nằm ở simulator bịa mã đơn, không phải năng lực agent → Flag,
> không tính vào lỗi agent. Tương tự traj_009: user gửi "###STOP###" khi agent chưa hỏi "anything else I can help you with"
> (dừng sớm) và traj_051: "As an AI language model..." (phá vai).

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local) scores pass^1 = 0.4300 and Run 3 (Ref) scores pass^1 = 0.9000, a total gap of +47.0 percentage points (+47 passes). The OFAT decomposition is Δ_Harness = +24.0 pp (+24 passes, 51% of the gap); Δ_Simulator = +7.0 pp (+7 passes, 15% of the gap); Δ_Model = +16.0 pp (+16 passes, 34% of the gap), and the deltas add up exactly to the gap. The largest layer is the Harness layer (+24.0 pp), so fixing the Harness is priority #1. Against the GV reference (pass^1 = 0.9000), the replication residual (Ref - Run 3) is +0.0 pp (+0 passes).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.
> **#1 Harness / Infra Error (70/95 lỗi, 73.7 %, leverage 0.9).** Gần hết (67 ca) là rule 5b: tool output bị
> "[truncated by harness]" nên agent không thấy item_id/payment_history và không thực hiện được write nào; 3 ca còn lại
> là 5a (termination_reason = infra_error). Fix N21: bỏ/nới giới hạn cắt output của tool trong harness (hoặc trả JSON rút gọn có chọn lọc các trường
> items, status, payment_history thay vì cắt cụt), và cho phép gọi song song các read tool như harness ref.
> Metric kỳ vọng: số ca bucket Harness/Infra giảm mạnh, pass^1 dev-clean tăng từ 0.472 (hướng tới mức Δ_Harness +24 pp
> đo được ở OFAT), pass^4 tăng từ 0.333.
>
> **#2 Tool Schema / Arg Error (9/95, 9.5 %, leverage 0.7).** Write tool trả "Error: invalid arguments for ...: missing 1
> required positional argument" (agent gọi modify_pending_order_address / cancel_pending_order / return / exchange mà thiếu
> một tham số bắt buộc như address, reason, payment_method_id) và không bao giờ gọi lại thành công. Fix N21: thêm vào system prompt
> schema đầy đủ của từng write tool (address phải có đủ address1, address2, city, state, country, zip; item_ids là chuỗi
> 10 chữ số lấy từ get_order_details) và vòng tự sửa: khi tool trả "Error: invalid arguments" thì đọc lỗi, sửa tham số,
> gọi lại tối đa 1 lần. Metric kỳ vọng: bucket Tool Schema về ~0, pass^1 tăng thêm vài điểm %, không tăng cost/solved task.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
