# Kiến trúc pipeline — Lab Day 10

**Nhóm:** Nhóm 1 người - Nguyễn Thế Giáp (2A202600912)  
**Cập nhật:** 2026-06-10

---

## 1. Sơ đồ luồng (bắt buộc có 1 diagram: Mermaid / ASCII)

```mermaid
flowchart LR
	A[data/raw/policy_export_dirty.csv] --> B[Ingest]
	B --> C[Transform / cleaning_rules.py]
	C --> D[cleaned_*.csv]
	C --> E[quarantine_*.csv]
	D --> F[Expectation suite / quality.expectations]
	F --> G[Embed Chroma day10_kb]
	G --> H[Serving cho Day 08/09]
	D --> I[manifest_*.json]
	I --> J[Freshness check]
	B --> K[run_*.log có run_id]
```

- Freshness được đo từ `latest_exported_at` trong manifest.
- `run_id` được ghi vào log và metadata khi embed.
- Quarantine tách riêng để truy vết thay vì drop im lặng.

---

## 2. Ranh giới trách nhiệm

| Thành phần | Input | Output | Owner nhóm |
|------------|-------|--------|--------------|
| Ingest | `data/raw/policy_export_dirty.csv` | `raw_records`, log run | Nguyễn Thế Giáp |
| Transform | raw rows | `artifacts/cleaned/*.csv`, `artifacts/quarantine/*.csv` | Nguyễn Thế Giáp |
| Quality | cleaned rows | expectation results (warn/halt), quyết định halt | Nguyễn Thế Giáp |
| Embed | cleaned CSV | upsert vào Chroma collection `day10_kb` | Nguyễn Thế Giáp |
| Monitor | manifest + SLA | `freshness_check` PASS/WARN/FAIL | Nguyễn Thế Giáp |

---

## 3. Idempotency & rerun

- Embed dùng `upsert(ids=chunk_id)` nên không nhân bản vector khi rerun.
- Có cơ chế prune ID không còn trong cleaned snapshot trước khi upsert.
- Chứng cứ:
	- Run `sprint2-rerun-all`: `embed_upsert count=36`.
	- Run `sprint4-recover-rerun-all`: `embed_upsert count=36`, không phình ngoài snapshot.
	- Run `fix-gq06-final`: `embed_upsert count=42` do mở thêm nguồn `access_control_sop` và chunk SLA bổ sung.
	- Kết luận: collection ổn định theo snapshot cleaned, rerun không tạo bản sao vô hạn.

---

## 4. Liên hệ Day 09

- Day 10 dùng export dạng CSV để mô phỏng lớp dữ liệu trung gian trước khi index.
- Sau khi clean + validate, pipeline đẩy snapshot sạch vào Chroma `day10_kb`.
- Retrieval/agent của Day 09 có thể dùng lại collection này hoặc map sang collection riêng, miễn đảm bảo dữ liệu đã qua kiểm soát quality.

---

## 5. Rủi ro đã biết

- Dữ liệu mẫu có `exported_at` cũ nên freshness thường FAIL nếu SLA 24h.
- Nếu không theo dõi `hits_forbidden`, câu trả lời có thể đúng bề mặt nhưng context vẫn dính chunk stale.
- Grading JSONL đã chạy và pass 10/10 sau khi sửa allowlist `access_control_sop` và tăng recall chunk escalation 10 phút.
