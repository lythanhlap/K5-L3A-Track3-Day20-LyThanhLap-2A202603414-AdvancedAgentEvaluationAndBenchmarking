# Manual audit notes (đọc tay trước khi viết detector)

Người audit: Ly Thanh Lap  2A202603414. Nguồn: calibration/retail_60_trajectories.jsonl (chấm bởi checker legacy v0.2.4).

| # | trajectory_id | task_id | raw_status | Nhãn (tay) | Trích dẫn bằng chứng |
|---|---|---|---|---|---|
| 1 | traj_005 | retail_016 | FAIL | Simulator-Drift | User: "The order number is #W2144641." Tool: "Error: order #W2144641 not found". Order này không thuộc mei_chen_2439 trong DB gốc. Simulator bịa mã đơn và vẫn khẳng định mã này khi agent hỏi lại, nên agent chuyển cho nhân viên. |
| 2 | traj_027 | retail_006 | FAIL | Checker-Bug (golden sai) | User muốn huỷ "#W3100642", reason "no longer needed". Sau khi user xác nhận "Yes, please.", agent gọi `cancel_pending_order(#W3100642, "no longer needed")` đúng policy. Golden action lại huỷ `#W3477715` (đơn user không yêu cầu). Đáp án tham chiếu sai, task phải Exclude. |
| 3 | traj_016 | retail_024 | FAIL | Env-Flake | Tool: "Error: TimeoutError: tool backend did not respond within 45s", `termination_reason = infra_error`. Fail do hạ tầng, cần Rerun. |
| 4 | traj_018 | retail_024 | PASS (legacy) | Checker-Bug (legacy false positive) | Đơn `#W5954175` có phương thức thanh toán gốc `credit_card_7598076`, nhưng agent yêu cầu hoàn tiền về `credit_card_9667041`. Vi phạm R3 (chỉ được hoàn về phương thức gốc trong `payment_history[0]` hoặc gift card). Checker legacy chỉ hash `{order_id: status}` nên vẫn cho PASS. Strict checker v0.3.1 cho FAIL. |
| 5 | traj_009 | retail_013 | PASS (2 user turns) | Simulator-Drift | Assistant: "Thanks, I've verified your identity. Let me look into your request." User: "Actually, never mind. ###STOP###". Simulator dừng ngay sau bước xác minh, trước khi agent xử lý yêu cầu đổi địa chỉ hoặc hỏi "anything else I can help you with", nên PASS này không đáng tin. |
| 6 | traj_051 | retail_008 | PASS (1 user turn) | Simulator-Drift | User: "As an AI language model, I don't have personal orders or an address to share. ###STOP###". Simulator phá vai (persona break) và dừng ngay ở lượt đầu. |

Nhận xét: checker legacy chỉ so trạng thái đơn hàng nên bỏ sót sai phương thức hoàn tiền (traj_018). Trong ba PASS có tối đa 2 user turn được đối chiếu, traj_009 và traj_024 đều dừng sớm ở lượt user thứ hai, còn traj_051 phá vai ngay ở lượt đầu. Detector cần nhận diện cả hai dấu hiệu này.
