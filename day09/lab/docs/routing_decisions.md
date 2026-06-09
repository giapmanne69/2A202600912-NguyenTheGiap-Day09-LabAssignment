# Routing Decisions Log — Lab Day 09

**Nhóm:** Nhóm 1 người  
**Ngày:** 2026-06-09

> **Hướng dẫn:** Ghi lại ít nhất **3 quyết định routing** thực tế từ trace của nhóm.
> Không ghi giả định — phải từ trace thật (`artifacts/traces/`).
> 
> Mỗi entry phải có: task đầu vào → worker được chọn → route_reason → kết quả thực tế.

---

## Routing Decision #1

**Task đầu vào:**
> Khách hàng có thể yêu cầu hoàn tiền trong bao nhiêu ngày? (q02)

**Worker được chọn:** `policy_tool_worker`  
**Route reason (từ trace):** `task contains policy/access/refund signal -> policy_tool_worker (MCP enabled) | needs_tool=yes`  
**MCP tools được gọi:** `search_kb`  
**Workers called sequence:** `policy_tool_worker -> synthesis_worker`

**Kết quả thực tế:**
- final_answer (ngắn): Khách hàng được yêu cầu hoàn tiền trong 7 ngày làm việc kể từ xác nhận đơn hàng.
- confidence: `0.10`
- Correct routing? Yes

**Nhận xét:** _(Routing này đúng hay sai? Nếu sai, nguyên nhân là gì?)_

Routing đúng vì câu hỏi cần policy rule và policy worker đã gọi MCP để lấy bằng chứng trực tiếp từ `policy_refund_v4.txt`.

---

## Routing Decision #2

**Task đầu vào:**
> ERR-403-AUTH là lỗi gì và cách xử lý? (q09)

**Worker được chọn:** `human_review` (sau đó approve -> retrieval)  
**Route reason (từ trace):** `unknown error code without policy/retrieval context -> human_review | needs_tool=no | human approved → retrieval`  
**MCP tools được gọi:** `[]`  
**Workers called sequence:** `human_review -> retrieval_worker -> synthesis_worker`

**Kết quả thực tế:**
- final_answer (ngắn): Không đủ thông tin trong tài liệu nội bộ.
- confidence: `0.30`
- Correct routing? Yes

**Nhận xét:**

Routing đúng theo hướng an toàn: mã lỗi lạ được chuyển HITL trước khi tiếp tục retrieval để tránh hallucination.

---

## Routing Decision #3

**Task đầu vào:**
> Ticket P1 lúc 2am, cần cấp Level 2 access tạm thời cho contractor + notify stakeholders theo SLA (q15)

**Worker được chọn:** `retrieval_worker`  
**Route reason (từ trace):** `task contains P1/SLA/ticket signal -> retrieval_worker (operational evidence first) | risk_high=true | needs_tool=no`  
**MCP tools được gọi:** `[]`  
**Workers called sequence:** `retrieval_worker -> synthesis_worker`

**Kết quả thực tế:**
- final_answer (ngắn): Trả về được cả quy trình notification theo SLA và quy trình cấp quyền tạm thời, nhưng không đi qua policy_tool.
- confidence: `0.14`
- Correct routing? No

**Nhận xét:**

Đây là mismatch quan trọng: câu multi-hop có cả access + P1 nên supervisor nên ưu tiên nhánh policy_tool (MCP) hoặc hybrid route, thay vì retrieval-only.

---

## Routing Decision #4 (tuỳ chọn — bonus)

**Task đầu vào:**
> Contractor cần Admin Access (Level 3) để khắc phục sự cố P1 đang active (q13)

**Worker được chọn:** `retrieval_worker`  
**Route reason:** `task contains P1/SLA/ticket signal -> retrieval_worker (operational evidence first) | needs_tool=no`

**Nhận xét: Đây là trường hợp routing khó nhất trong lab. Tại sao?**

Câu có cả ngữ cảnh incident (P1) và access control (Level 3). Rule hiện tại ưu tiên incident nên route retrieval, làm giảm khả năng khai thác policy/access signal bằng MCP.

---

## Tổng kết

### Routing Distribution

| Worker | Số câu được route | % tổng |
|--------|------------------|--------|
| retrieval_worker | 10 | 66.7% |
| policy_tool_worker | 5 | 33.3% |
| human_review | 0 (as supervisor_route) | 0.0% |

### Routing Accuracy

> Trong số X câu nhóm đã chạy, bao nhiêu câu supervisor route đúng?

- Câu route đúng: 12 / 15
- Câu route sai (đã sửa bằng cách nào?): 3 (q02, q13, q15) — đề xuất thêm luật ưu tiên access/refund khi câu chứa đồng thời P1 + access/policy.
- Câu trigger HITL: 1 (q09)

### Lesson Learned về Routing

> Quyết định kỹ thuật quan trọng nhất nhóm đưa ra về routing logic là gì?  
> (VD: dùng keyword matching vs LLM classifier, threshold confidence cho HITL, v.v.)

1. Rule-based routing có lợi thế debug nhanh nhờ deterministic và route_reason rõ.
2. Cần hybrid routing cho câu multi-hop (SLA + Access), tránh bias retrieval-only.

### Route Reason Quality

> Nhìn lại các `route_reason` trong trace — chúng có đủ thông tin để debug không?  
> Nếu chưa, nhóm sẽ cải tiến format route_reason thế nào?

Đủ tốt để debug nhanh vì đã có tín hiệu route + needs_tool + risk. Cải tiến tiếp theo: thêm `route_score` và `matched_keywords` để giải thích rõ hơn vì sao chọn route khi câu có nhiều intent cùng lúc.
