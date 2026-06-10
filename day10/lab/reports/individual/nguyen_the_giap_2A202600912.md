# Báo Cáo Cá Nhân — Lab Day 10: Data Pipeline & Observability

**Họ và tên:** Nguyễn Thế Giáp (2A202600912)  
**Vai trò:** Ingestion / Cleaning / Embed / Monitoring — phụ trách toàn bộ do nhóm 1 người  
**Ngày nộp:** 2026-06-10  
**Độ dài yêu cầu:** 400–650 từ

---

## 1. Tôi phụ trách phần nào? (80–120 từ)

**File / module:**

- `etl_pipeline.py` (run, embed, manifest, freshness command)
- `transform/cleaning_rules.py` (rule clean + quarantine)
- `quality/expectations.py` (expectation warn/halt)
- `docs/data_contract.md`, `docs/pipeline_architecture.md`, `docs/runbook.md`, `docs/quality_report.md`

**Kết nối với thành viên khác:**

Nhóm chỉ có một người nên tôi trực tiếp đảm nhận cả bốn vai trò Ingestion, Cleaning/Quality, Embed/Idempotency và Monitoring/Docs. Tôi phối hợp theo checklist sprint: sprint 1 chốt ingest + contract, sprint 2 chốt rule/expectation, sprint 3 chốt inject/eval, sprint 4 chốt freshness/docs/report.

**Bằng chứng (commit / comment trong code):**

Bằng chứng vận hành nằm trong các run `sprint1-rerun-all`, `sprint2-rerun-all`, `sprint3-inject (inject-bad-rerun-all)`, `sprint3-recover (sprint4-recover-rerun-all)`, `fix-gq06-final` tại `artifacts/logs/*.log` và `artifacts/manifests/*.json`.

---

## 2. Một quyết định kỹ thuật (100–150 từ)

Quyết định kỹ thuật quan trọng nhất của tôi là phân lớp kiểm soát chất lượng theo mức `halt` và `warn`. Những điều kiện có thể làm agent trả lời sai chính sách (refund 14 ngày, sai định dạng ngày hiệu lực, lỗi exported_at) được đặt vào kiểm soát chặt để không publish dữ liệu bẩn. Các điều kiện làm sạch ngôn ngữ hoặc giảm nhiễu retrieval được để mức cảnh báo nhằm giữ luồng ổn định. Tôi cũng dùng chiến lược idempotent khi embed: `upsert` theo `chunk_id` và prune ID không còn trong snapshot cleaned trước khi publish. Nhờ đó, khi rerun liên tiếp (`sprint1-rerun-all` đến Sprint3-recover) collection không bị phình ngoài số lượng snapshot hiện hành và không tích lũy vector cũ.

---

## 3. Một lỗi hoặc anomaly đã xử lý (100–150 từ)

Anomaly rõ nhất là `freshness_check=FAIL` dù pipeline vẫn `PIPELINE_OK`. Tôi phát hiện qua lệnh monitoring ở sprint 4: `python etl_pipeline.py freshness --manifest artifacts/manifests/manifest_sprint4-recover-rerun-all.json`, kết quả `reason=freshness_sla_exceeded`. Khi đối chiếu manifest, `latest_exported_at=2026-04-11T00:00:00` cũ hơn SLA 24h nên FAIL là đúng về vận hành dữ liệu, không phải lỗi code pipeline. Ngoài ra tôi xử lý thêm anomaly chấm điểm: `gq_d10_10` fail do thiếu allowlist `access_control_sop` và `gq_d10_06` fail do retrieval chưa kéo được cụm “10 phút”; sau khi fix rule clean, 10/10 câu grading đã pass.

---

## 4. Bằng chứng trước / sau (80–120 từ)

Tôi dùng evidence trực tiếp từ eval CSV ở sprint 3:

- Run sạch trước inject (`artifacts/eval/before_inject_eval_rerun_all.csv`), dòng `q_refund_window`: `contains_expected=yes`, `hits_forbidden=no`.
- Run inject-bad (`artifacts/eval/after_inject_bad_rerun_all.csv`), dòng `q_refund_window`: `contains_expected=yes`, nhưng `hits_forbidden=yes`.
- Run recover (`artifacts/eval/after_recover_eval_rerun_all.csv`), dòng `q_refund_window`: quay lại `hits_forbidden=no`.

Với `q_leave_version`, cả trước inject và sau recover đều giữ `contains_expected=yes`, `hits_forbidden=no`, `top1_doc_expected=yes`, cho thấy rule loại bản HR cũ hoạt động ổn định. Kết quả grading cuối cùng trong `artifacts/eval/grading_run.jsonl` là 10/10 câu đạt.

---

## 5. Cải tiến tiếp theo (40–80 từ)

Nếu có thêm 2 giờ, tôi sẽ chốt nhánh Distinction bằng một việc cụ thể: mở rộng eval thành bộ slice >=5 câu (refund, leave, SLA, lockout, password reset), xuất một bảng tổng hợp pass/fail theo từng câu và từng run (`inject-bad` vs `sprint3-recover`). Sau đó chạy `grading_run.py` để hoàn tất JSONL chấm điểm.
