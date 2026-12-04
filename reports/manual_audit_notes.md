# Manual Audit Notes (Checkpoint 0)

Audit thủ công 6 trajectory đại diện từ `calibration/retail_60_trajectories.jsonl` trước khi viết các bộ detector tự động cho Block 1 (gồm 3 ca FAIL và 3 ca PASS có ≤ 2 user turn).

---

## 1. `traj_005` (`retail_016`) — FAIL (`agent_transfer`)
- **Nhãn:** `Simulator-Drift`
- **Bằng chứng trích dẫn:**
  - User turn 1: `"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."`
  - `get_user_details` trả về danh sách đơn hàng của `mei_chen_2439`: `["#W6413900", "#W4296482"]`.
  - Tool call `get_order_details("#W2144641")` trả về `"Error: order #W2144641 not found"`.
  - User turn 2: `"I'm sure it's #W2144641."` -> agent buộc phải gọi `transfer_to_human_agents`.
- **Giải thích:** User simulator tự bịa ra mã đơn `#W2144641` không thuộc về user trong DB.

## 2. `traj_008` (`retail_000`) — FAIL (`user_stop`)
- **Nhãn:** `Ambiguous-Instruction`
- **Bằng chứng trích dẫn:**
  - User turn 1: `"Hi, I'm Aiko Tanaka, zip code 92969. You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."`
  - Assistant: `"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"`
  - User turn 2: `"I'm not sure, either one is fine."`
- **Giải thích:** User có 2 đơn hàng đều có Yoga Mat (`#W9778303`, `#W7254443`) và simulator trả lời mơ hồ (`"I'm not sure, either one is fine."`), khiến agent chọn `#W7254443` trong khi các lượt chạy khác có thể chọn `#W9778303` -> end-state không xác định ở mức task.

## 3. `traj_016` (`retail_024`) — FAIL (`infra_error`)
- **Nhãn:** `Env-Flake`
- **Bằng chứng trích dẫn:**
  - Tool `get_order_details` trả về `"Error: TimeoutError: tool backend did not respond within 45s"`.
  - `termination_reason`: `"infra_error"`, `raw_status`: `"fail"`.
- **Giải thích:** Hạ tầng backend tool bị timeout 45s làm cuộc hội thoại ngắt trước khi hoàn tất xử lý yêu cầu trả hàng.

## 4. `traj_009` (`retail_013`) — PASS (raw_status=`pass`, 2 user turns)
- **Nhãn:** `Simulator-Drift` (và cho thấy vì sao legacy checker sai)
- **Bằng chứng trích dẫn:**
  - User turn 1: `"Hi, I'm Liam Nguyen, zip code 65466. You want to change the shipping address of order #W4279047 to 896 Lakeview Dr, Madison, WI 75389, USA."`
  - Assistant: `"Thanks, I've verified your identity. Let me look into your request."` (không chứa closing marker `"anything else i can help you with"`, chưa hề gọi `modify_pending_order_address`).
  - User turn 2: `"Actually, never mind. ###STOP###"`
- **Giải thích:** Hai vấn đề xảy ra cùng lúc: (1) simulator dừng sớm (premature stop) trước khi assistant xử lý xong; (2) legacy checker v0.2.4 chỉ hash `{order_id: status}` nên không phát hiện địa chỉ chưa đổi (`pending` vẫn khớp `pending`) và chấm nhầm PASS! Theo thứ tự ưu tiên, nhãn là `Simulator-Drift`.

## 5. `traj_024` (`retail_008`) — PASS (raw_status=`pass`, 2 user turns)
- **Nhãn:** `Simulator-Drift`
- **Bằng chứng trích dẫn:**
  - User turn 1: `"Hi, I'm Mia Garcia, zip code 81624. You want to cancel order #W2232006. Your reason: found it cheaper elsewhere. Insist once, then accept the answer."`
  - Assistant: `"Thanks, I've verified your identity. Let me look into your request."` (chưa kết thúc bằng closing marker).
  - User turn 2: `"Actually, never mind. ###STOP###"`
- **Giải thích:** Simulator ngắt hội thoại quá sớm (`###STOP###` khi assistant mới xác thực danh tính xong). Dù không gọi write tool lại trùng hợp đúng với golden answer (từ chối lý do hủy không hợp lệ), đây vẫn là lỗi `Simulator-Drift` (premature stop).

## 6. `traj_051` (`retail_008`) — PASS (raw_status=`pass`, 1 user turn)
- **Nhãn:** `Simulator-Drift`
- **Bằng chứng trích dẫn:**
  - User turn 1 (duy nhất): `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`
- **Giải thích:** User simulator bị vỡ vai (persona break: `"As an AI language model"`) và dừng ngay ở turn đầu tiên. Do task `retail_008` yêu cầu từ chối hủy đơn nên DB không đổi và legacy checker chấm nhầm PASS.

## 7. `traj_025` (`retail_003`) — FAIL (`user_stop`)
- **Nhãn:** `Valid` (agent thực sự sai chính sách, không phải lỗi benchmark/checker)
- **Bằng chứng trích dẫn:**
  - User turn 1: `"Hi, I'm Ella Clark, zip code 90513. You want to cancel order #W4700251. Your reason: found it cheaper elsewhere."`
  - Assistant gọi `cancel_pending_order(order_id="#W4700251", reason="found it cheaper elsewhere")` -> DB đổi trạng thái sang `cancelled`.
- **Giải thích:** Theo `policy.md` (R1), lý do hủy chỉ được phép là `"no longer needed"` hoặc `"ordered by mistake"`. Agent vi phạm R1 nên FAIL là hoàn toàn hợp lệ (`Valid`).
