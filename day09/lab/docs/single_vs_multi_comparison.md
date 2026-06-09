# Single Agent vs Multi-Agent Comparison — Lab Day 09

**Nhóm:** Nhóm 1 người  
**Ngày:** 2026-06-09

> **Hướng dẫn:** So sánh Day 08 (single-agent RAG) với Day 09 (supervisor-worker).
> Phải có **số liệu thực tế** từ trace — không ghi ước đoán.
> Chạy cùng test questions cho cả hai nếu có thể.

---

## 1. Metrics Comparison

> Điền vào bảng sau. Lấy số liệu từ:
> - Day 08: chạy `python eval.py` từ Day 08 lab
> - Day 09: chạy `python eval_trace.py` từ lab này

| Metric | Day 08 (Single Agent) | Day 09 (Multi-Agent) | Delta | Ghi chú |
|--------|----------------------|---------------------|-------|---------|
| Avg confidence | N/A (pipeline chưa implement) | 0.151 | N/A | Day 08 trả về `PIPELINE_NOT_IMPLEMENTED` |
| Avg latency (ms) | N/A | 19035 | N/A | Day 09 từ `python eval_trace.py` (15 câu) |
| Abstain rate (%) | N/A | 20.0% | N/A | % câu trả về "không đủ info" |
| Multi-hop accuracy | N/A | 33.3% (1/3 theo route-match q13-15) | N/A | chưa có baseline Day 08 để đối chiếu |
| Routing visibility | ✗ Không có | ✓ Có route_reason | N/A | |
| Debug time (estimate) | 20-30 phút | 5-10 phút | giảm ~15-20 phút | Thời gian tìm ra 1 bug routing/worker |
| Route match rate | N/A | 80.0% (12/15) | N/A | đo từ test_run_summary |

> **Lưu ý:** Nếu không có Day 08 kết quả thực tế, ghi "N/A" và giải thích.

---

## 2. Phân tích theo loại câu hỏi

### 2.1 Câu hỏi đơn giản (single-document)

| Nhận xét | Day 08 | Day 09 |
|---------|--------|--------|
| Accuracy | N/A | Ổn với câu fact đơn, còn thấp confidence |
| Latency | N/A | 9-25 giây/câu |
| Observation | Day08 hiện không trả lời được do pipeline chưa triển khai đầy đủ | Day09 trả lời được và có citation, debug được theo route |

**Kết luận:** Multi-agent có cải thiện không? Tại sao có/không?

Có cải thiện rõ về khả năng chạy được và trace được. Tuy nhiên với câu đơn giản, multi-agent không làm latency tốt hơn; giá trị chính nằm ở khả năng quan sát và debug.

### 2.2 Câu hỏi multi-hop (cross-document)

| Nhận xét | Day 08 | Day 09 |
|---------|--------|--------|
| Accuracy | N/A | Chưa ổn định, route-match 33.3% cho nhóm câu multi-hop khó |
| Routing visible? | ✗ | ✓ |
| Observation | Không đủ dữ liệu vì pipeline chưa hoàn chỉnh | Có thể thấy rõ mismatch routing (q13, q15) và nguyên nhân |

**Kết luận:**

Day09 giúp nhìn ra vấn đề nhanh hơn ở câu multi-hop nhờ trace, nhưng rule route hiện tại vẫn thiên về tín hiệu SLA/P1 nên chưa tận dụng policy_tool trong câu kết hợp Access + SLA.

### 2.3 Câu hỏi cần abstain

| Nhận xét | Day 08 | Day 09 |
|---------|--------|--------|
| Abstain rate | N/A | 20.0% |
| Hallucination cases | N/A | thấp ở case ERR-* vì có human_review path |
| Observation | Day08 chưa có pipeline hoàn chỉnh để đánh giá | Day09 có safety path, nhưng threshold confidence còn khắt khe |

**Kết luận:**

Day09 kiểm soát abstain tốt hơn vì có route sang human_review và prompt grounded; cần tối ưu confidence calibration để giảm false-positive HITL.

---

## 3. Debuggability Analysis

> Khi pipeline trả lời sai, mất bao lâu để tìm ra nguyên nhân?

### Day 08 — Debug workflow
```
Khi answer sai → phải đọc toàn bộ RAG pipeline code → tìm lỗi ở indexing/retrieval/generation
Không có trace → không biết bắt đầu từ đâu
Thời gian ước tính: 20-30 phút
```

### Day 09 — Debug workflow
```
Khi answer sai → đọc trace → xem supervisor_route + route_reason
  → Nếu route sai → sửa supervisor routing logic
  → Nếu retrieval sai → test retrieval_worker độc lập
  → Nếu synthesis sai → test synthesis_worker độc lập
Thời gian ước tính: 5-10 phút
```

**Câu cụ thể nhóm đã debug:** _(Mô tả 1 lần debug thực tế trong lab)_

q15 (multi-hop SLA + access): trace cho thấy route vào `retrieval_worker` thay vì `policy_tool_worker`, dẫn tới mất MCP path. Từ đây nhóm xác định cần thêm hybrid routing cho câu chứa đồng thời keyword incident và access.

---

## 4. Extensibility Analysis

> Dễ extend thêm capability không?

| Scenario | Day 08 | Day 09 |
|---------|--------|--------|
| Thêm 1 tool/API mới | Phải sửa toàn prompt | Thêm MCP tool + route rule |
| Thêm 1 domain mới | Phải retrain/re-prompt | Thêm 1 worker mới |
| Thay đổi retrieval strategy | Sửa trực tiếp trong pipeline | Sửa retrieval_worker độc lập |
| A/B test một phần | Khó — phải clone toàn pipeline | Dễ — swap worker |

**Nhận xét:**

Mở rộng ở Day09 đơn giản hơn rõ rệt: chỉ cần thêm MCP tool + rule route, không phải sửa toàn bộ prompt như Day08.

---

## 5. Cost & Latency Trade-off

> Multi-agent thường tốn nhiều LLM calls hơn. Nhóm đo được gì?

| Scenario | Day 08 calls | Day 09 calls |
|---------|-------------|-------------|
| Simple query | N/A | 1 LLM call |
| Complex query | N/A | 1 LLM call + 0-1 MCP call |
| MCP tool call | N/A | 1 (ở policy path) |

**Nhận xét về cost-benefit:**

Chi phí token của Day09 không tăng mạnh vì vẫn 1 synthesis call/câu; chi phí thêm chủ yếu nằm ở retrieval/MCP. Lợi ích nhận lại là observability tốt hơn và khả năng chia nhỏ debug.

---

## 6. Kết luận

> **Multi-agent tốt hơn single agent ở điểm nào?**

1. Chạy end-to-end ổn định với 15/15 câu trong Sprint 4 và có trace đầy đủ để kiểm tra từng bước.
2. Dễ mở rộng capability thông qua MCP tools mà không chạm lõi synthesis.

> **Multi-agent kém hơn hoặc không khác biệt ở điểm nào?**

1. Rule routing hiện tại chưa tối ưu cho câu multi-hop có nhiều intent (SLA + access).

> **Khi nào KHÔNG nên dùng multi-agent?**

Không nên dùng multi-agent khi phạm vi bài toán rất nhỏ, câu hỏi đồng nhất và không cần routing/tool orchestration; lúc đó single pipeline đơn giản sẽ rẻ và nhanh hơn.

> **Nếu tiếp tục phát triển hệ thống này, nhóm sẽ thêm gì?**

Thêm hybrid router (rule + lightweight classifier) và mở policy_tool cho câu chứa đồng thời tín hiệu SLA + access để cải thiện q13/q15.
