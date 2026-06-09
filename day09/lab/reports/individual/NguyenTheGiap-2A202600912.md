# Báo Cáo Cá Nhân — Lab Day 09: Multi-Agent Orchestration

**Họ và tên:** Nguyễn Thế Giáp  
**Vai trò trong nhóm:** Supervisor Owner + Worker Owner + MCP Owner + Trace & Docs Owner (nhóm 1 người)  
**Ngày nộp:** 2026-06-09

---

## 1. Tôi phụ trách phần nào?

Trong lab này tôi phụ trách toàn bộ pipeline vì nhóm chỉ có 1 người. Ở lớp điều phối, tôi làm `graph.py` với `AgentState`, `supervisor_node`, `route_decision`, và `run_graph`, bảo đảm route đúng và có `route_reason`. Ở lớp xử lý nghiệp vụ, tôi làm ba worker: `workers/retrieval.py` (truy xuất bằng chứng), `workers/policy_tool.py` (kiểm tra policy và gọi tool), `workers/synthesis.py` (tổng hợp câu trả lời grounded).

Ở phần công cụ ngoài, tôi làm `mcp_server.py` theo Mock Standard mode với 4 tools: `search_kb`, `get_ticket_info`, `check_access_permission`, `create_ticket`. Trong policy flow, worker gọi tool qua `dispatch_tool()`. Ở phần trace và đánh giá, tôi làm `eval_trace.py` để chạy test, grading, và xuất artifact. Bằng chứng là có đủ `artifacts/eval_report.json`, `artifacts/test_run_summary.json`, `artifacts/grading_run.jsonl`, cùng các trace trong `artifacts/traces/`.

## 2. Tôi đã ra một quyết định kỹ thuật gì?

Quyết định kỹ thuật quan trọng nhất tôi chủ động chọn là dùng routing rule-based bằng keyword ở supervisor thay vì dùng LLM classifier ngay từ Sprint 1. Hai phương án tôi cân nhắc là: (1) gọi LLM để phân loại intent rồi route; (2) dùng luật đơn giản, ưu tiên tín hiệu nghiệp vụ chính như P1/SLA/ticket cho retrieval và policy/access/refund cho policy tool. Tôi chọn phương án (2).

Lý do chính là tính ổn định và khả năng debug trong thời gian lab ngắn. Với rule-based, cùng một input cho route lặp lại được, dễ xác minh qua `route_reason`, dễ truy ngược nếu sai. Bằng chứng là trace thể hiện rõ hai nhánh chính: nhánh retrieval khi câu có tín hiệu SLA/P1 và nhánh policy khi câu có tín hiệu hoàn tiền/quyền truy cập.

Trade-off là giảm linh hoạt ở câu nhiều intent đồng thời. Ở một số câu multi-hop, route có thể thiên về retrieval do tín hiệu từ khóa mạnh hơn, làm policy context chưa được khai thác tối đa.

## 3. Tôi đã sửa một lỗi gì?

Lỗi thực tế lớn nhất tôi gặp là `eval_trace.py` bị crash trên Windows khi đọc trace để tổng hợp báo cáo. Triệu chứng là pipeline dừng ở bước phân tích với `UnicodeDecodeError` kiểu `charmap`.

Root cause nằm ở thao tác đọc file trace dùng encoding mặc định của Windows (cp1252), trong khi dữ liệu trace chứa UTF-8 tiếng Việt. Tôi sửa bằng fallback: `utf-8` -> `utf-8-sig` -> `latin-1`. Tôi cũng bổ sung hướng tính metric từ batch hiện tại để tránh nhiễu do trace lịch sử.

Kết quả sau sửa: `python eval_trace.py` chạy end-to-end với 15 test questions và sinh đủ artifact; `python eval_trace.py --grading` tạo `artifacts/grading_run.jsonl` đủ 10 dòng. Bước phân tích ổn định hơn trên Windows.

## 4. Tôi tự đánh giá đóng góp của mình

Điểm tôi làm tốt nhất là giữ được luồng end-to-end xuyên suốt 4 sprint: route được, worker chạy độc lập, policy gọi MCP, và trace đủ trường để kiểm chứng. Nhờ vậy, khi có lỗi tôi xác định nhanh hơn vị trí lỗi.

Điểm tôi còn yếu là chưa tối ưu chất lượng route cho các câu multi-intent khó. Một số trường hợp cần đồng thời bằng chứng vận hành và policy, nhưng route ban đầu vẫn thiên về một phía. Điều này làm chất lượng trả lời chưa ổn định tuyệt đối ở các câu khó.

Với nhóm 1 người, toàn bộ tiến độ phụ thuộc vào tôi ở mọi mắt xích: nếu một phần chưa xong thì pipeline nộp bài không thể hoàn chỉnh. Tôi không phụ thuộc thành viên khác, nhưng vẫn phụ thuộc thời điểm public `grading_questions.json` và ổn định API/embedding.

## 5. Nếu có thêm 2 giờ, tôi sẽ làm gì?

Tôi sẽ nâng supervisor từ rule-based thuần sang hybrid routing (rule + classifier nhẹ) cho nhóm câu có nhiều intent đồng thời. Lý do là trace hiện tại cho thấy route đôi lúc nghiêng quá nhanh về retrieval theo keyword mạnh, làm policy/MCP chưa được kích hoạt đúng thời điểm. Tôi kỳ vọng cải tiến này tăng độ đầy đủ câu trả lời mà vẫn giữ khả năng giải thích qua `route_reason`.
