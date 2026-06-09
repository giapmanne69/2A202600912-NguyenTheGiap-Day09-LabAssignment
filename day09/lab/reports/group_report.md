# Báo Cáo Nhóm — Lab Day 09: Multi-Agent Orchestration

**Tên nhóm:** Nhóm 1 người  
**Thành viên:**
| Tên | Vai trò | Email |
|-----|---------|-------|
| Nguyễn Thế Giáp | Supervisor Owner + Worker Owner + MCP Owner + Trace & Docs Owner | giap200496@gmail.com |

**Ngày nộp:** 2026-06-09  
**Repo:** 2A202600912-NguyenTheGiap-Day09-LabAssignment
**Độ dài khuyến nghị:** 600–1000 từ

---

## 1. Kiến trúc nhóm đã xây dựng (150–200 từ)

**Hệ thống tổng quan:**

Nhóm triển khai mô hình supervisor-worker bằng Python thuần trong graph.py. Kiến trúc gồm 3 worker theo worker_contracts.yaml: retrieval_worker, policy_tool_worker, synthesis_worker. Luồng chạy: supervisor sinh supervisor_route + route_reason rồi gọi worker phù hợp, sau đó synthesis tạo final answer. State AgentState lưu history, workers_called, latency_ms, run_id để truy vết.

Ở Sprint 3, nhóm tích hợp Mock MCP Standard trong mcp_server.py với 4 tools: search_kb, get_ticket_info, check_access_permission, create_ticket. Policy worker gọi MCP qua dispatch_tool. Trace lưu đủ mcp_tools_used, mcp_tool_called, mcp_result.

Kết quả vận hành: graph.py chạy ổn, route được cả retrieval và policy; 3 worker test độc lập đều pass; mcp_server.py test discovery/call/error đều pass; trace được ghi trong artifacts/traces.

**Routing logic cốt lõi:**

Nhóm chọn rule-based keyword routing cho Sprint 1:
- Task có tín hiệu vận hành (`p1`, `sla`, `ticket`, `escalation`) -> `retrieval_worker`
- Task có tín hiệu policy/access/refund -> `policy_tool_worker`
- Task có mã lỗi không rõ (`ERR-*`) không có ngữ cảnh -> `human_review`

Mỗi lần route đều ghi lý do vào `route_reason` để hỗ trợ debug.

**MCP tools đã tích hợp:**
- `search_kb`: Có trong `mcp_server.py`, gọi từ `policy_tool_worker` khi cần truy vấn policy context.
- `get_ticket_info`: Có trong `mcp_server.py`, dùng cho ngữ cảnh ticket/P1.
- Bằng chứng trace: run `run_20260609_112810.json` ghi `workers_called=["policy_tool_worker", "synthesis_worker"]`, `mcp_tool_called=["search_kb"]`, và `mcp_result` chứa output thực từ tool.

---

## 2. Quyết định kỹ thuật quan trọng nhất (200–250 từ)

**Quyết định:** Dùng keyword/rule-based routing trong supervisor thay vì gọi LLM classifier ở Sprint 1.

**Bối cảnh vấn đề:**

Mục tiêu Sprint 1 là tách monolith thành orchestrator dễ kiểm chứng. Nếu dùng LLM classifier ngay từ đầu thì route khó lặp lại, độ trễ tăng, và khó debug khi sai.

**Phương án cân nhắc:**

- Rule-based keyword routing: nhanh, deterministic, dễ debug qua `route_reason`, nhưng kém linh hoạt với câu hỏi lạ.
- LLM classifier: linh hoạt hơn, nhưng độ trễ và chi phí cao hơn, khó kiểm soát route khi cần tính nhất quán.

**Phương án đã chọn và lý do:**

Chọn rule-based để bảo đảm tính deterministic, đáp ứng tiêu chí route đúng nhiều loại task và ghi route_reason rõ. Với nhóm 1 người, cách này giúp khóa nhanh baseline trước khi tối ưu nâng cao.

**Bằng chứng từ trace/code:**

```
Route   : retrieval_worker
Reason  : task contains P1/SLA/ticket signal -> retrieval_worker (operational evidence first) | needs_tool=no

Route   : policy_tool_worker
Reason  : task contains policy/access/refund signal -> policy_tool_worker (MCP enabled) | needs_tool=yes
```

---

## 3. Kết quả grading questions (150–200 từ)

**Tổng điểm raw ước tính:** 79 / 96

**Cập nhật Sprint 4:** Đã chạy `python eval_trace.py --grading` và sinh `artifacts/grading_run.jsonl` (10/10 câu). Raw score là ước tính theo rubric; điểm chính thức do giảng viên chấm.

**Câu pipeline xử lý tốt nhất:**
- ID: `gq10` — Trả lời đúng temporal scoping (đơn trước 01/02/2026 không áp dụng policy v4), kết luận rõ và bám đúng policy version.

**Câu pipeline fail hoặc partial:**
- ID: `gq05` — Kết luận sai trọng tâm về khả năng cấp Level 4 cho contractor (trả lời theo hướng từ chối).  
  Root cause: route đúng (`policy_tool_worker`) nhưng reasoning synthesis chưa bám chặt scope + role mapping trong SOP.

**Câu gq07 (abstain):** Nhóm xử lý thế nào?

Nhóm abstain đúng: trả lời “Không đủ thông tin trong tài liệu nội bộ”, không bịa con số phạt SLA. Đây là case quan trọng để tránh penalty hallucination.

**Câu gq09 (multi-hop khó nhất):** Trace ghi được 2 workers không? Kết quả thế nào?

Với grading set hiện tại, câu `gq09` là mật khẩu; trace đi `retrieval_worker -> synthesis_worker`, trả đúng mốc 90 ngày + nhắc trước 7 ngày, nhưng thiếu rõ kênh đổi mật khẩu nên chỉ ở mức partial.

---

## 4. So sánh Day 08 vs Day 09 — Điều nhóm quan sát được (150–200 từ)

**Metric thay đổi rõ nhất (có số liệu):**

Debuggability tăng rõ nhất: Day09 có route visibility (`route_reason`) và trace worker-level. Trong test run 15 câu, `routing_distribution` là 66.7% retrieval / 33.3% policy, `avg_latency` 19035ms, `abstain_rate` 20.0%.

**Điều nhóm bất ngờ nhất khi chuyển từ single sang multi-agent:**

Điểm bất ngờ là khả năng khoanh vùng lỗi rất nhanh: chỉ cần mở trace là thấy ngay lỗi thuộc route, retrieval hay synthesis. Chi phí latency có tăng, nhưng thời gian debug giảm đáng kể.

**Trường hợp multi-agent KHÔNG giúp ích hoặc làm chậm hệ thống:**

Các câu đơn giản một-fact (ví dụ store credit 110%) không hưởng lợi nhiều từ orchestration; overhead routing + retrieval làm thời gian trả lời dài hơn kỳ vọng single-pass.

---

## 5. Phân công và đánh giá nhóm (100–150 từ)

**Phân công thực tế:**

| Thành viên | Phần đã làm | Sprint |
|------------|-------------|--------|
| Nguyễn Thế Giáp | Supervisor + Workers + MCP + Trace/Docs (nhóm 1 người) | 1-4 |

**Điều nhóm làm tốt:**

Hoàn thành Sprint 1-4 theo contract và checklist; có test độc lập từng worker, test MCP server riêng, và kiểm thử end-to-end trước khi chạy grading.

**Điều nhóm làm chưa tốt hoặc gặp vấn đề về phối hợp:**

Do mô hình 1 người nên tốc độ ổn nhưng thiếu phản biện chéo; phần Sprint 4 chưa được chốt sớm.

**Nếu làm lại, nhóm sẽ thay đổi gì trong cách tổ chức?**

Giữ checklist theo sprint ngay từ đầu và chốt trace evidence sau mỗi lần pass test, không dồn cuối buổi.

---

## 6. Nếu có thêm 1 ngày, nhóm sẽ làm gì? (50–100 từ)

Nếu có thêm 1 ngày, nhóm sẽ ưu tiên nâng cấp routing từ rule-based sang hybrid (rule + lightweight classifier) cho câu có nhiều intent đồng thời (SLA + access). Bằng chứng là các case tương tự q13/q15 trong test run vẫn bị route thiên về retrieval, làm giảm độ ổn định ở multi-hop.

---

*File này lưu tại: `reports/group_report.md`*  