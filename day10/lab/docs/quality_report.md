# Quality report — Lab Day 10 (nhóm)

**run_id:** sprint1-rerun-all, sprint2-rerun-all, sprint3-inject (inject-bad-rerun-all), sprint3-recover (sprint4-recover-rerun-all), fix-gq06-final  
**Ngày:** 2026-06-10

---

## 1. Tóm tắt số liệu

| Chỉ số | Trước (sprint1-rerun-all) | Sau clean/recover (sprint3-recover) | Sau fix grading (fix-gq06-final) | Ghi chú |
|--------|----------------------------|-----------------------------------------------|----------------------------------|---------|
| raw_records | 247 | 247 | 247 | Nguồn raw giữ nguyên để so sánh tác động rule/expectation |
| cleaned_records | 36 | 36 | 42 | Tăng sau fix vì bổ sung allowlist + làm giàu chunk retrieval |
| quarantine_records | 211 | 211 | 205 | Giảm khi cho phép thêm nguồn hợp lệ |
| Expectation halt? | Không | Không | Không | Các expectation halt chính đều PASS trong run sạch |

---

## 2. Before / after retrieval (bắt buộc)

Đã hoàn tất kịch bản inject và đo before/after bằng eval CSV.

**Câu hỏi then chốt:** refund window (`q_refund_window`)  
**Trước inject (index sạch):** `contains_expected=yes`, `hits_forbidden=no` trong `before_inject_eval_rerun_all.csv`.  
**Sau inject-bad:** `contains_expected=yes`, nhưng `hits_forbidden=yes` trong `after_inject_bad_rerun_all.csv` do top-k chứa chunk stale 14 ngày.  
**Sau recover sạch:** quay lại `hits_forbidden=no` trong `after_recover_eval_rerun_all.csv`.

**Merit (khuyến nghị):** versioning HR — `q_leave_version` (`contains_expected`, `hits_forbidden`, `top1_doc_expected`)  
**Trước inject:** `contains_expected=yes`, `hits_forbidden=no`, `top1_doc_expected=yes`.  
**Sau inject-bad:** vẫn giữ `contains_expected=yes`, `hits_forbidden=no`, `top1_doc_expected=yes` (không thoái hóa nhờ rule HR stale).  
**Sau recover:** giữ ổn định như trước inject.

Chứng cứ file:
- `artifacts/eval/before_inject_eval_rerun_all.csv`
- `artifacts/eval/after_inject_bad_rerun_all.csv`
- `artifacts/eval/after_recover_eval_rerun_all.csv`
- `artifacts/logs/run_inject-bad-rerun-all.log`

---

## 3. Freshness & monitor

Kết quả các run sạch hiện tại: `freshness_check=FAIL` với lý do `freshness_sla_exceeded`.

Diễn giải nhất quán:
- SLA hiện tại đặt theo tuổi dữ liệu snapshot (`latest_exported_at`) trong manifest.
- Dataset mẫu có `latest_exported_at` cũ hơn ngưỡng 24h nên FAIL là hợp lý.
- FAIL này phản ánh chất lượng vận hành dữ liệu, không đồng nghĩa pipeline code lỗi.

Nếu cần PASS có chủ đích cho demo vận hành, có thể:
- Tăng `FRESHNESS_SLA_HOURS` phù hợp ngữ cảnh snapshot lịch sử, hoặc
- Cập nhật timestamp `exported_at` của dữ liệu thử nghiệm rồi rerun.

---

## 4. Corruption inject (Sprint 3)

Mapping artifact Sprint 3 (để tra nhanh trong log):
- Sprint3-inject (run_id thật: `inject-bad-rerun-all`): `artifacts/logs/run_inject-bad-rerun-all.log`
- Manifest sprint3-inject: `artifacts/manifests/manifest_inject-bad-rerun-all.json`
- Sprint3-recover (run_id thật: `sprint4-recover-rerun-all`): `artifacts/logs/run_sprint4-recover-rerun-all.log`
- Manifest sprint3-recover: `artifacts/manifests/manifest_sprint4-recover-rerun-all.json`
- Eval before/after: `artifacts/eval/before_inject_eval_rerun_all.csv`, `artifacts/eval/after_inject_bad_rerun_all.csv`, `artifacts/eval/after_recover_eval_rerun_all.csv`

Đã thực hiện inject có chủ đích:
- Lệnh (Sprint3-inject): `python etl_pipeline.py run --run-id inject-bad-rerun-all --no-refund-fix --skip-validate`.
- Kết quả mong đợi đã xảy ra: expectation `refund_no_stale_14d_window` **FAIL (halt)** với `violations=2`, nhưng pipeline vẫn publish vì có `--skip-validate`.
- Log có cảnh báo rõ: chỉ dùng cho demo Sprint 3.

Sau đó nhóm chạy recover sạch:
- Lệnh (Sprint3-recover): `python etl_pipeline.py run --run-id sprint4-recover-rerun-all`.
- Expectation refund quay lại PASS (`violations=0`) và retrieval phục hồi (`hits_forbidden=no` ở `q_refund_window`).

---

## 5. Trạng thái grading theo SCORING

- Đã chạy `grading_run.py` và tạo `artifacts/eval/grading_run.jsonl`.
- Kết quả cuối cùng: **10/10 câu pass**.
- Hai lỗi đã xử lý ở pha cuối: `gq_d10_06` (bổ sung signal “10 phút” trong retrieval) và `gq_d10_10` (allowlist `access_control_sop`).

---

## 6. Hạn chế & việc chưa làm

- Chưa mở rộng bộ eval dạng slice >=5 câu hoặc LLM-judge (hướng Distinction mở rộng).
