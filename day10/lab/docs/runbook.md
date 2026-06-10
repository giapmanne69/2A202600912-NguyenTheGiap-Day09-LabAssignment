# Runbook — Lab Day 10 (incident tối giản)

---

## Symptom

- Agent trả lời sai phiên bản chính sách (ví dụ trả lời “14 ngày làm việc” thay vì “7 ngày làm việc”).
- Pipeline chạy `PIPELINE_OK` nhưng log có `freshness_check=FAIL`.
- Kết quả eval tăng `hits_forbidden` hoặc `top1_doc_matches=false` ở các câu liên quan refund/leave.

---

## Detection

- Freshness trong log run: `freshness_check=FAIL {"reason": "freshness_sla_exceeded"}`.
- Manifest có `latest_exported_at` quá cũ so với thời điểm chạy.
- Expectation suite có thể vẫn PASS, nên freshness phải được theo dõi riêng như một tín hiệu vận hành.
- Eval retrieval: theo dõi `contains_expected`, `hits_forbidden`, `top1_doc_matches`.

---

## Diagnosis

| Bước | Việc làm | Kết quả mong đợi |
|------|----------|------------------|
| 1 | Kiểm tra `artifacts/manifests/*.json` (run mới nhất) | Xác nhận `latest_exported_at`, `run_timestamp`, `cleaned_records`, `quarantine_records` |
| 2 | Đối chiếu SLA trong `.env` (`FRESHNESS_SLA_HOURS`) | Biết rõ đang áp SLA theo ngữ cảnh nào (snapshot hay pipeline run) |
| 3 | Mở `artifacts/quarantine/*.csv` | Xác định có lỗi dữ liệu đi kèm (schema/date/version) hay không |
| 4 | Chạy `python eval_retrieval.py --out artifacts/eval/before_after_eval.csv` | Xem dữ liệu stale có làm xấu retrieval không |
| 5 | Kiểm tra `artifacts/logs/run_*.log` | Xác nhận expectation PASS/FAIL và chuỗi xử lý end-to-end |

---

## Mitigation

- Trường hợp lab với dữ liệu mẫu cũ: `freshness_check=FAIL` là hợp lý, ghi chú rõ trong báo cáo rằng đây là **snapshot cũ**.
- Nếu muốn PASS có chủ đích để demo vận hành:
	- Cách 1: tăng `FRESHNESS_SLA_HOURS` phù hợp với snapshot lịch sử.
	- Cách 2: cập nhật `exported_at` trong dữ liệu thử nghiệm sang mốc mới hơn và chạy lại pipeline.
- Nếu eval cho thấy ảnh hưởng chất lượng trả lời: rerun pipeline chuẩn, sau đó rerun eval để xác nhận cải thiện.
- Nếu hệ thống thật: tạm gắn cờ “data stale” cho agent trước khi tiếp tục publish.

---

## Known incidents (đã xử lý)

| Incident | Dấu hiệu | Nguyên nhân gốc | Cách xử lý tối thiểu |
|----------|----------|------------------|----------------------|
| `gq_d10_10` fail | `top1_doc_matches=false`, top-1 rơi vào FAQ | Thiếu `access_control_sop` trong allowlist nên source hợp lệ bị loại khỏi cleaned | Thêm `access_control_sop` vào allowlist và rerun pipeline |
| `gq_d10_06` fail | `contains_expected=false` với cụm escalation | Chunk SLA chưa giữ đủ signal “10 phút” ở top-k retrieval | Làm giàu chunk SLA để giữ cụm escalation ngắn gọn, rồi rerun pipeline |

Lệnh xác nhận sau fix:
- `python grading_run.py --out artifacts/eval/grading_run.jsonl`
- `python instructor_quick_check.py --grading artifacts/eval/grading_run.jsonl`

---

## Prevention

- Thống nhất một quy ước duy nhất và ghi trong docs/report:
	- SLA áp cho **data snapshot age**, hoặc
	- SLA áp cho **pipeline run freshness**.
- Không trộn hai cách diễn giải trong cùng một kỳ chấm.
- Bổ sung cảnh báo freshness theo ngưỡng vào checklist run hàng ngày.
- Gán owner theo dõi freshness và quy định hành động khi FAIL (tiếp tục có điều kiện hay chặn publish).
- Lưu lại bằng chứng nhất quán: log, manifest, và dòng giải thích trong quality report/runbook.
