# Data contract — Lab Day 10

Người phụ trách: Nguyễn Thế Giáp (2A202600912)

Đồng bộ với [contracts/data_contract.yaml](../contracts/data_contract.yaml).

---

## 1. Nguồn dữ liệu (source map)

| Nguồn | Phương thức ingest | Failure mode chính | Metric / alert |
|-------|--------------------|--------------------|----------------|
| data/raw/policy_export_dirty.csv | Batch CSV theo run (etl_pipeline.py run) | Duplicate chunk, doc_id lạ, ngày không ISO, stale version | raw_records, cleaned_records, quarantine_records trong log/manifest |
| data/docs/policy_refund_v4.txt | Canonical reference để đối chiếu nội dung refund | Export mang nội dung stale 14 ngày | expectation[refund_no_stale_14d_window] (halt) |
| data/docs/hr_leave_policy.txt | Canonical reference policy leave | Có bản 10 ngày phép cứ bị trộn vào export | expectation[hr_leave_no_stale_10d_annual] (halt) |
| data/docs/sla_p1_2026.txt | Canonical reference SLA ticket | Escalation 10 phút không được retrieval ổn định ở top-k | grading gq_d10_06, top1 doc match |
| data/docs/access_control_sop.txt | Canonical reference access control | Bị quarantine nhầm nếu thiếu allowlist | grading gq_d10_10, top1 doc match |

---

## 2. Schema cleaned

| Cột | Kiểu | Bắt buộc | Ghi chú |
|-----|------|----------|---------|
| chunk_id | string | Có | ID ổn định để upsert idempotent vào vector index |
| doc_id | string | Có | Thuộc allowlist canonical_sources trong contract |
| chunk_text | string | Có | Độ dài tối thiểu 8 kí tự |
| effective_date | date | Có | Định dạng ISO YYYY-MM-DD |
| exported_at | datetime | Có | Dùng để tính freshness SLA |

---

## 3. Quy tắc quarantine vs drop

- Record vi phạm schema/allowlist/date/version được đưa vào quarantine CSV tại artifacts/quarantine.
- Không drop im lặng: luôn ghi log quarantine_records và đường dẫn quarantine_csv.
- Approve merge lại: owner dữ liệu (Nguyễn Thế Giáp) review quarantine, sửa nguồn raw, sau đó rerun pipeline.

---

## 4. Phiên bản vá canonical

- Source of truth refund window: data/docs/policy_refund_v4.txt (refund 7 ngày).
- Rule stale refund 14 ngày được đánh dấu halt trong expectation suite.
- Policy versioning HR: mốc tối thiểu trong contract là 2026-01-01 để loại nội dung leave cũ.

---

## 5. Chứng cứ Sprint 1

- Lệnh chạy: python etl_pipeline.py run --run-id sprint1-rerun-all
- Kết quả: raw_records=247, cleaned_records=36, quarantine_records=211
- Artifact tạo ra: artifacts/cleaned/cleaned_sprint1-rerun-all.csv, artifacts/quarantine/quarantine_sprint1-rerun-all.csv, artifacts/manifests/manifest_sprint1-rerun-all.json
