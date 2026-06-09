# System Architecture — Lab Day 09

**Nhóm:** Nhóm 1 người  
**Ngày:** 2026-06-09
**Version:** 1.0

---

## 1. Tổng quan kiến trúc

> Mô tả ngắn hệ thống của nhóm: chọn pattern gì, gồm những thành phần nào.

**Pattern đã chọn:** Supervisor-Worker  
**Lý do chọn pattern này (thay vì single agent):**

Tách rõ trách nhiệm giữa điều phối (supervisor) và xử lý chuyên biệt (workers) để tăng khả năng debug. Khi câu trả lời sai, có thể khoanh vùng theo trace (`supervisor_route`, `route_reason`, `workers_called`, `mcp_tool_called`) thay vì phải đọc toàn bộ pipeline như mô hình single-agent. Pattern này cũng giúp mở rộng nhanh qua MCP tools mà không sửa logic synthesis.

---

## 2. Sơ đồ Pipeline

> Vẽ sơ đồ pipeline dưới dạng text, Mermaid diagram, hoặc ASCII art.
> Yêu cầu tối thiểu: thể hiện rõ luồng từ input → supervisor → workers → output.

**Ví dụ (ASCII art):**
```
User Request
     │
     ▼
┌──────────────┐
│  Supervisor  │  ← route_reason, risk_high, needs_tool
└──────┬───────┘
       │
   [route_decision]
       │
  ┌────┴────────────────────┐
  │                         │
  ▼                         ▼
Retrieval Worker     Policy Tool Worker
  (evidence)           (policy check + MCP)
  │                         │
  └─────────┬───────────────┘
            │
            ▼
      Synthesis Worker
        (answer + cite)
            │
            ▼
         Output
```

**Sơ đồ thực tế của nhóm:**

```
User question
  -> Supervisor (keyword routing + risk flag)
      -> retrieval_worker (operational/SLA/ticket path)
      -> policy_tool_worker (policy/access/refund path + MCP search_kb)
      -> human_review (ERR-* unknown context)
  -> synthesis_worker (grounded answer + citation)
  -> save_trace (artifacts/traces/run_*.json)
```

---

## 3. Vai trò từng thành phần

### Supervisor (`graph.py`)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Nhiệm vụ** | Phân tích task, chọn worker route, set risk/needs_tool và ghi route_reason |
| **Input** | `task` + state hiện tại |
| **Output** | supervisor_route, route_reason, risk_high, needs_tool |
| **Routing logic** | Rule-based: ưu tiên `retrieval_worker` cho P1/SLA/ticket; route `policy_tool_worker` cho policy/refund/access; `ERR-*` không rõ ngữ cảnh thì vào `human_review` |
| **HITL condition** | Trigger human_review khi `ERR-*`; hoặc confidence synthesis thấp sẽ set `hitl_triggered` |

### Retrieval Worker (`workers/retrieval.py`)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Nhiệm vụ** | Retrieve evidence từ ChromaDB và ghi `retrieved_chunks`, `retrieved_sources` |
| **Embedding model** | `all-MiniLM-L6-v2` |
| **Top-k** | 3 |
| **Stateless?** | Yes |

### Policy Tool Worker (`workers/policy_tool.py`)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Nhiệm vụ** | Chạy policy check và gọi MCP thay cho truy cập KB trực tiếp trong policy flow |
| **MCP tools gọi** | `search_kb` (chính), có sẵn `get_ticket_info`, `check_access_permission`, `create_ticket` |
| **Exception cases xử lý** | `flash_sale`, `digital_product`, `activated_product` |

### Synthesis Worker (`workers/synthesis.py`)

| Thuộc tính | Mô tả |
|-----------|-------|
| **LLM model** | OpenRouter `openai/gpt-oss-120b:free` (fallback OpenAI/Gemini) |
| **Temperature** | 0.1 |
| **Grounding strategy** | Prompt ép trả lời chỉ từ context + citation theo source |
| **Abstain condition** | Không có evidence phù hợp thì trả lời "Không đủ thông tin trong tài liệu nội bộ" |

### MCP Server (`mcp_server.py`)

| Tool | Input | Output |
|------|-------|--------|
| search_kb | query, top_k | chunks, sources |
| get_ticket_info | ticket_id | ticket details |
| check_access_permission | access_level, requester_role | can_grant, approvers |
| create_ticket | priority, title, description | ticket_id, url, created_at |

---

## 4. Shared State Schema

> Liệt kê các fields trong AgentState và ý nghĩa của từng field.

| Field | Type | Mô tả | Ai đọc/ghi |
|-------|------|-------|-----------|
| task | str | Câu hỏi đầu vào | supervisor đọc |
| supervisor_route | str | Worker được chọn | supervisor ghi |
| route_reason | str | Lý do route | supervisor ghi |
| retrieved_chunks | list | Evidence từ retrieval | retrieval ghi, synthesis đọc |
| policy_result | dict | Kết quả kiểm tra policy | policy_tool ghi, synthesis đọc |
| mcp_tools_used | list | Tool calls đã thực hiện | policy_tool ghi |
| final_answer | str | Câu trả lời cuối | synthesis ghi |
| confidence | float | Mức tin cậy | synthesis ghi |
| mcp_tool_called | list | Danh sách tên tool MCP đã gọi | policy_tool ghi |
| mcp_result | list | Kết quả trả về từ MCP tools | policy_tool ghi |
| workers_called | list | Chuỗi worker đã đi qua | mọi node ghi |
| latency_ms | int | Tổng thời gian xử lý | graph ghi |

---

## 5. Lý do chọn Supervisor-Worker so với Single Agent (Day 08)

| Tiêu chí | Single Agent (Day 08) | Supervisor-Worker (Day 09) |
|----------|----------------------|--------------------------|
| Debug khi sai | Khó — không rõ lỗi ở đâu | Dễ hơn — test từng worker độc lập |
| Thêm capability mới | Phải sửa toàn prompt | Thêm worker/MCP tool riêng |
| Routing visibility | Không có | Có route_reason trong trace |
| Khả năng audit tool call | Không có log tool rõ ràng | Có `mcp_tool_called`, `mcp_result` |

**Nhóm điền thêm quan sát từ thực tế lab:**

Từ run 15 câu gần nhất, route phân bố 66.7% retrieval và 33.3% policy; có 1 case đi qua human_review (q09). Điểm yếu hiện tại là rule ưu tiên SLA/P1 khiến một số câu multi-hop access + P1 (q13, q15) chưa route vào policy_tool.

---

## 6. Giới hạn và điểm cần cải tiến

> Nhóm mô tả những điểm hạn chế của kiến trúc hiện tại.

1. Rule routing hiện tại ưu tiên mạnh tín hiệu P1/SLA nên dễ miss nhánh policy trong câu multi-hop access + incident.
2. Retrieval hiện top_k cố định = 3, chưa adaptive theo độ phức tạp câu hỏi.
3. Ngưỡng confidence đang conservative, dễ bật hitl_triggered ở synthesis.
