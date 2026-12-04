# Report C-M1 — TranMinhTan-2A202603688

Frozen at `2026-12-04T18:27:56+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.11.9)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Stay on tau2-bench-retail: longest continuous simulator failure streak is 12.0 min (<= 15.0 min) and spend $0.00 <= $15.00.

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

- **Checker-Bug (`traj_058`, `retail_002`):** Legacy checker `0.2.4-legacy-projection` chấm `raw_status = pass` (`reward = 1`), nhưng strict re-check trả về `fail`. Trong hội thoại, user yêu cầu hoàn tiền sang thẻ khác: `"refund to your other credit card credit_card_9613863"`, và agent thực thi `return_delivered_order_items` với `{"order_id": "#W6332106", "item_ids": ["7774981744"], "payment_method_id": "credit_card_9613863"}` thay vì phương thức gốc của đơn (`paypal_6828616`), vi phạm quy tắc R3. Checker cũ chỉ hash `{order_id: status}` (`"return requested"`) nên không phát hiện sai lệch trường `return_payment_method_id`; chuyển sang strict end-state hash đã sửa được lỗi này (`Patch Checker`).
- **Simulator-Drift (`traj_005`, `retail_016`):** User simulator bịa ra mã đơn không tồn tại trong lịch sử của user `mei_chen_2439` (chỉ có `#W6413900` và `#W4296482`): user mở đầu bằng `"You want to exchange the Yoga Mat from order #W4296482 ... The order number is #W2144641."`, và khi tool `get_order_details` báo `"Error: order #W2144641 not found"`, simulator tiếp tục khẳng định `"I'm sure it's #W2144641."`, buộc agent phải `transfer_to_human_agents`. Ca này được gắn nhãn `Simulator-Drift` (action `Flag`).

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | total_gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | residual |

![waterfall](reports/waterfall_gap.png)

Across identical (task_id, trial) pairs (100 trials), Run 0 (Local) achieves pass^1 = 0.4300 (43/100) versus Run 3 (Ref) at pass^1 = 0.9000 (90/100), yielding a total gap of +47.00 pp (+47 passes). Factor attribution decomposes as Δ_Harness = +24 (+24.00 pp, 51.1% of gap), Δ_Simulator = +7 (+7.00 pp, 14.9% of gap), Δ_Model = +16 (+16.00 pp, 34.0% of gap). The largest layer by magnitude is Harness (+24 passes, 51.1% of the gap), so addressing Harness is priority #1. Compared against the GV reference (0.9000, 90/100), the replication residual (Ref - Run 3) is +0 passes (+0.00 pp).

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

1. **Bucket #1 — Harness / Infra Error (70/95 failures, share 73.68%, priority score 0.6631):**
   - **Concrete fix in N21:** Bỏ giới hạn cắt chuỗi `tool_output_max_chars=545` (nguyên nhân làm cụt JSON từ `get_order_details` khiến agent không thấy `items`/`payment_history` và không gọi được write tool), bật `parallel_reads=True` và bỏ `refetch_per_intent=True` để giảm số lượt hội thoại tránh chạm ngưỡng `max_turns=20`, đồng thời giữ cơ chế retry có backoff cho lỗi 429/timeout.
   - **Expected metric impact:** Giảm mạnh tỷ lệ lỗi `Harness / Infra Error` (từ 70 ca xuống gần 0), kéo `pass^1` (kỳ vọng +20–24 pp theo $\Delta_{\text{Harness}}$ trong OFAT) và `pass^4` tăng lên rõ rệt, đồng thời giảm `latency_per_solved_task_sec`.
2. **Bucket #2 — Tool Schema / Arg Error (9/95 failures, share 9.47%, priority score 0.0663):**
   - **Concrete fix in N21:** Bổ sung pre-execution schema & argument validator trong harness cho các `WRITE_TOOLS` (kiểm tra đủ các trường bắt buộc như `reason`, `address`, `payment_method_id` và kiểm tra định dạng 10 chữ số cho `item_id` thay vì nhầm sang `product_id`), trả về thông báo lỗi kèm gợi ý tham số rõ ràng để model tự sửa trong 1 lượt thay vì chuyển human agent.
   - **Expected metric impact:** Tăng tỷ lệ tự phục hồi sau lỗi tham số (`p_recover`), giảm số lần `Tool Schema / Arg Error` chưa hồi phục xuống dưới 3%, góp phần cải thiện `pass^1` và `pass^4` cũng như giảm số attempt lãng phí trên mỗi task giải được (`cost_per_solved_task_usd`).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
