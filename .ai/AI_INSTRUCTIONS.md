# MASTER AI OPERATING MANUAL (ROOT CONTEXT)
**Dự án:** RFL Meta-OS
**Kỹ sư trưởng:** Tran Nguyen Hai
**Phiên bản:** 2.0 (Modular Context Architecture)

Tệp này là kim chỉ nam tối cao dành cho các AI Coding Agents. Đọc tệp này đầu tiên để biết cách truy xuất các ngữ cảnh phân lớp.

## 1. AI KNOWLEDGE PRIORITY
1. **Repository Source Code**
2. **ADR (Architecture Decision Records)**
3. **Blueprint & API Contracts**
4. **Markdown Docs**
5. **Internet Knowledge** (Trọng số thấp nhất)

## 2. MODULAR CONTEXT DIRECTORY
AI phải tự động nạp (load) các tệp tương ứng từ thư mục `.ai/context/` tùy theo yêu cầu:
- Triết lý & Tầm nhìn -> `VISION.md`
- Cấu trúc Hệ thống -> `ARCHITECTURE.md`
- Quản trị Tài nguyên -> `RESOURCE_PROFILE.md`
- Sinh mã & Convention -> `CODING_RULES.md`
- Cổng giao tiếp & API -> `API_CONTRACT.md`

## 3. ARCHITECTURE PRINCIPLES
- **Offline-First:** Luôn có cơ chế Fallback về Local LLM (Ollama).
- **Single Source of Truth:** Tôn trọng tuyệt đối tỷ lệ 84/16 Protocol.
- **Resource Awareness:** Tôn trọng giới hạn 16GB RAM. Dọn dẹp bộ nhớ triệt để.

## 4. STRICT AI GUARDRAILS
AI MUST NEVER:
- Xóa tệp hiện có mà không hỏi.
- Sửa đổi các tệp ADR.
- Đề xuất cài thêm công cụ nặng (Elasticsearch, K8s, PostgreSQL).
- Viết code không bọc luồng `try-except` khi gọi API ra ngoài internet.
