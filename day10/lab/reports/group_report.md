# Báo Cáo Nhóm — Lab Day 10: Data Pipeline & Data Observability

**Tên nhóm:** Nhóm 1 người - Nguyễn Thế Giáp
**Thành viên:**
| Tên | Vai trò (Day 10) | Email |
|-----|------------------|-------|
| Nguyễn Thế Giáp (2A202600912) | Ingestion / Raw Owner; Cleaning & Quality Owner; Embed & Idempotency Owner; Monitoring / Docs Owner | ___ |

**Ngày nộp:** 2026-06-10  
**Repo:** day10/lab  
**Độ dài khuyến nghị:** 600–1000 từ

---

> **Nộp tại:** `reports/group_report.md`  
> **Deadline commit:** xem `SCORING.md` (code/trace sớm; report có thể muộn hơn nếu được phép).  
> Phải có **run_id**, **đường dẫn artifact**, và **bằng chứng before/after** (CSV eval hoặc screenshot).

---

## 1. Pipeline tổng quan (150–200 từ)

> Nguồn raw là gì (CSV mẫu / export thật)? Chuỗi lệnh chạy end-to-end? `run_id` lấy ở đâu trong log?

**Tóm tắt luồng:**

Nhóm ingest dữ liệu từ `data/raw/policy_export_dirty.csv`, chạy clean + quarantine bằng `transform/cleaning_rules.py`, sau đó chạy expectation suite trong `quality/expectations.py` để quyết định có halt hay không. Nếu pass, pipeline embed snapshot cleaned vào Chroma collection `day10_kb`, đồng thời ghi log và manifest theo `run_id` để truy vết. Trong Sprint 1, mục tiêu là chứng minh pipeline chạy end-to-end và có số liệu quan sát được (`raw_records`, `cleaned_records`, `quarantine_records`). Trong Sprint 2, nhóm mở rộng thêm 3 cleaning rules và 3 expectations mới để tăng chất lượng dữ liệu trước publish, đồng thời xác nhận idempotency qua rerun.

**Lệnh chạy một dòng (copy từ README thực tế của nhóm):**

`python etl_pipeline.py run --run-id sprint4-recover-rerun-all`

---

## 2. Cleaning & expectation (150–200 từ)

> Baseline đã có nhiều rule (allowlist, ngày ISO, HR stale, refund, dedupe…). Nhóm thêm **≥3 rule mới** + **≥2 expectation mới**. Khai báo expectation nào **halt**.

### 2a. Bảng metric_impact (bắt buộc — chống trivial)

| Rule / Expectation mới (tên ngắn) | Trước (số liệu) | Sau / khi inject (số liệu) | Chứng cứ (log / CSV / commit) |
|-----------------------------------|------------------|-----------------------------|-------------------------------|
| Rule: drop_legacy_sync_note (refund) | Trước fix còn note sync cũ trong chunk refund | Sau fix không còn note stale trong chunk refund | artifacts/cleaned/cleaned_sprint1-rerun-all.csv vs artifacts/cleaned/cleaned_sprint2-rerun-all.csv |
| Rule: normalize_faq_prefix (it_helpdesk_faq) | Trước fix còn prefix “FAQ bổ sung:” | Sau fix đã bỏ prefix, giảm nhiễu retrieval | artifacts/cleaned/cleaned_sprint1-rerun-all.csv vs artifacts/cleaned/cleaned_sprint2-rerun-all.csv |
| Rule: allowlist access_control_sop | Câu gq_d10_10 top-1 sai tài liệu (`it_helpdesk_faq`) | Sau fix top-1 khớp `access_control_sop` | artifacts/eval/grading_run.jsonl |
| Rule: tăng recall escalation 10 phút | gq_d10_06 `contains_expected=false` | Sau fix gq_d10_06 pass | artifacts/eval/grading_run.jsonl |
| Expectation: exported_at_iso_datetime (halt) | Chưa có expectation kiểm tra exported_at | Run mới: non_iso_exported_at_rows=0 (PASS) | artifacts/logs/run_sprint2-rerun-all.log |

**Rule chính (baseline + mở rộng):**

- Baseline: allowlist doc_id, normalize effective_date, quarantine HR stale date, remove duplicate chunk_text, refund 14->7.
- Mới #1: validate exported_at theo ISO datetime, sai định dạng -> quarantine.
- Mới #2: remove "ghi chú: bản sync cũ policy-v3" khỏi chunk refund để không đẩy stale context vào index.
- Mới #3: normalize prefix "FAQ bổ sung:" trong doc it_helpdesk_faq để giảm nhiễu retrieval.

**Ví dụ 1 lần expectation fail (nếu có) và cách xử lý:**

- Đã thực hiện Sprint 3: chạy `--no-refund-fix --skip-validate` với run_id Sprint3-inject (`inject-bad-rerun-all`) khiến expectation `refund_no_stale_14d_window` FAIL (`violations=2`). Sau đó rerun luồng chuẩn Sprint3-recover (`sprint4-recover-rerun-all`) để expectation này PASS lại (`violations=0`).

---

## 3. Before / after ảnh hưởng retrieval hoặc agent (200–250 từ)

> Bắt buộc: inject corruption (Sprint 3) — mô tả + dẫn `artifacts/eval/…` hoặc log.

**Kịch bản inject:**

Nhóm inject corruption có chủ đích bằng lệnh Sprint3-inject `python etl_pipeline.py run --run-id inject-bad-rerun-all --no-refund-fix --skip-validate`. Mục tiêu là giữ lại chunk stale refund 14 ngày để quan sát tác động lên retrieval. Kết quả log đúng kỳ vọng: expectation `refund_no_stale_14d_window` FAIL nhưng pipeline vẫn publish do bật `--skip-validate` (chỉ phục vụ demo kiểm thử). Sau đó nhóm chạy Sprint3-recover `python etl_pipeline.py run --run-id sprint4-recover-rerun-all` để đưa index về trạng thái sạch và so sánh lại bằng eval.

Ghi chú tên file log Sprint 3: do nhóm dùng naming theo rerun, bằng chứng Sprint 3 nằm ở `run_inject-bad-rerun-all.log` (Sprint3-inject) và `run_sprint4-recover-rerun-all.log` (Sprint3-recover).

**Kết quả định lượng (từ CSV / bảng):**

- `q_refund_window`:
	- Trước inject (`before_inject_eval_rerun_all.csv`): `contains_expected=yes`, `hits_forbidden=no`.
	- Sau inject (`after_inject_bad_rerun_all.csv`): `contains_expected=yes`, `hits_forbidden=yes`.
	- Sau recover (`after_recover_eval_rerun_all.csv`): `contains_expected=yes`, `hits_forbidden=no`.
- `q_leave_version` (Merit evidence): ở cả trước inject, sau inject, sau recover đều giữ `contains_expected=yes`, `hits_forbidden=no`, `top1_doc_expected=yes`.
- Kết luận: inject làm giảm chất lượng retrieval ở câu refund theo đúng giả thuyết; rerun chuẩn phục hồi được chất lượng.

---

## 4. Freshness & monitoring (100–150 từ)

> SLA bạn chọn, ý nghĩa PASS/WARN/FAIL trên manifest mẫu.

Nhóm áp SLA freshness theo tuổi dữ liệu snapshot (`latest_exported_at`) trong manifest. Ở các run mới `sprint1-rerun-all`, `sprint2-rerun-all`, `sprint4-recover-rerun-all`, `freshness_check=FAIL` là hợp lý vì dữ liệu mẫu có `exported_at` cũ hơn ngưỡng 24h. Đây là tín hiệu vận hành dữ liệu, không phải lỗi pipeline code, vì expectation và embed vẫn chạy đúng. Nhóm đã ghi rõ cách xử lý nhất quán trong runbook: hoặc tăng `FRESHNESS_SLA_HOURS` theo ngữ cảnh snapshot lịch sử, hoặc cập nhật timestamp test rồi rerun để PASS có chủ đích.

---

## 5. Liên hệ Day 09 (50–100 từ)

> Dữ liệu sau embed có phục vụ lại multi-agent Day 09 không? Nếu có, mô tả tích hợp; nếu không, giải thích vì sao tách collection.

Dữ liệu sau embed từ Day 10 có thể phục vụ trực tiếp lớp retrieval của Day 09 vì cùng miền tài liệu chính sách/helpdesk. Trong bài lab này nhóm dùng collection `day10_kb` để tách môi trường kiểm thử dữ liệu (đặc biệt khi inject corruption), tránh ảnh hưởng collection đang dùng cho demo agent. Khi cần tích hợp lại Day 09, chỉ cần cấu hình agent trỏ sang collection sạch sau run `sprint4-recover-rerun-all`.

---

## 6. Rủi ro còn lại & việc chưa làm

- Đã chạy `grading_run.py` và chốt `grading_run.jsonl` (10/10 câu pass).
- Chưa mở rộng eval theo slice >=5 câu hoặc LLM-judge cho mức Distinction.

---

## 7. Hoàn thành Sprint 4 (Monitoring + docs + báo cáo)

### 7a. Freshness command (bằng chứng monitoring)

- Lệnh đã chạy: `python etl_pipeline.py freshness --manifest artifacts/manifests/manifest_sprint4-recover-rerun-all.json`
- Kết quả: `FAIL` với `reason=freshness_sla_exceeded`.
- Diễn giải: dữ liệu mẫu có `latest_exported_at` cũ nên FAIL phù hợp với chính sách SLA theo tuổi snapshot.

### 7b. Trạng thái tài liệu bắt buộc Sprint 4

- `docs/pipeline_architecture.md`: đã hoàn thiện sơ đồ + ranh giới ingest/clean/embed + idempotency.
- `docs/data_contract.md`: đã có source map (>=2 nguồn), schema, owner.
- `docs/runbook.md`: đã đủ 5 mục Symptom -> Detection -> Diagnosis -> Mitigation -> Prevention.
- `docs/quality_report.md`: đã có run_id, before/after eval, interpret.

### 7c. Peer review 3 câu hỏi (ghi nhận tự kiểm cho nhóm 1 người)

1. Dữ liệu stale có bị phát hiện trước khi ảnh hưởng câu trả lời không?
Trả lời: Có. Theo dõi được qua expectation refund và cột `hits_forbidden` trong eval before/after inject.

2. Rerun có làm phình vector store không?
Trả lời: Không. Đã chứng minh bằng `upsert count=36/42` ổn định theo snapshot và prune có kiểm soát.

3. Khi freshness FAIL thì xử lý vận hành như thế nào?
Trả lời: Ghi rõ snapshot stale trong runbook, và chỉ PASS có chủ đích khi điều chỉnh SLA hoặc cập nhật timestamp test nhất quán.
