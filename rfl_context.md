# RFL META-OS: MASTER SYSTEM CONTEXT
**Project:** RFL Meta-OS (Village Knowledge Station)
**Lead Architect:** Tran Nguyen Hai
**Version:** 3.0 (Optimized AI Operating Manual)

---

## 1. KNOWLEDGE PRIORITY (THỨ TỰ ƯU TIÊN KIẾN THỨC)
AI Agent bắt buộc truy xuất và ưu tiên dữ liệu theo thứ tự sau khi sinh mã:
1. **Repository Source Code** (Thực tế đang chạy)
2. **ADR** (Quyết định kiến trúc - VD: ADR0002)
3. **Blueprint & System Context** (Tệp này)
4. **Markdown Docs** (Tài liệu cục bộ)
5. **Local RAG** (Tri thức bản địa)
6. **Internet Knowledge** (Trọng số thấp nhất, KHÔNG ĐƯỢC ghi đè kiến trúc cục bộ)

---

## 2. PROJECT VISION & PHILOSOPHY
* **Mission:** Harvard Vietnam 2045 - Đưa thư viện số thành hạt nhân tri thức tại vùng sâu vùng xa.
* **Operating Model:** Thư viện container 20ft chạy năng lượng mặt trời (Off-the-grid), tích hợp Edge AI và IoT.
* **Core Philosophy:** * **Offline-First:** Sống sót và vận hành hoàn hảo không cần Internet (Zero-Defect).
  * **Voice-First:** Giao diện tương tác mộc mạc cho người nông dân.
  * **84/16 Protocol:** Phân bổ tài chính/tài nguyên nghiêm ngặt: 84% Thương mại, 16% Cộng đồng.

---

## 3. ARCHITECTURE PRINCIPLES & REPOSITORY MAP
Hệ thống tuân thủ nguyên lý: **Single Source of Truth**, **DRY**, **Stateless Service**, và **Event-Driven**.

**Ánh xạ mã nguồn (Repository Mapping):**
* `/submod-humanity`: Tuyên ngôn, triết học sư phạm (Socratic method).
* `/submod-engineering`: Firmware IoT (ESP32), C++, sơ đồ CAD, cấu hình mạng VLAN.
* `/submod-intelligence`: Edge AI, Vector DB (LanceDB/Milvus), TEI Reranker, Ollama.
* `/submod-process`: Node-RED Flows, Home Assistant, MQTT, Scripts đồng bộ Lai (ADR 0002).

---

## 4. RESOURCE PROFILES (QUẢN TRỊ TÀI NGUYÊN ĐỘNG)
Không hardcode RAM. Sử dụng biến môi trường `RAM_PROFILE` để cấu hình Docker `limits`.

**Profile: `edge16` (Mini PC 16GB RAM):**
* `os_native`: 1.5GB | `antigravity`: 1.0GB | `lancedb`: 2.5GB | `tei_reranker`: 1.5GB
* `ollama_embed`: 1.0GB | `ollama_llm` (Qwen2.5-7B): 5.0GB
* *Lưu ý:* Bắt buộc thiết lập `OLLAMA_KEEP_ALIVE=1m` để dọn dẹp RAM ngay sau khi offline inference.

**Profile: `edge32` (Mini PC 32GB RAM):**
* `ollama_llm`: 12GB (Hỗ trợ model lớn hơn hoặc concurrency cao).

---

## 5. INTERFACE CONTRACTS & API
**MQTT Giao tiếp phần cứng:**
* **Topic chuẩn:** `container/iot/[sensor_name]`
* **JSON Payload Schema bắt buộc:**
  ```json
  {
    "node_id": "string (VD: esp32_door_01)",
    "timestamp": "ISO 8601",
    "status": "string (VD: active, error)",
    "payload": "object/any"
  }

---

## 6. CODING RULES & CONVENTIONS

* Python: Tuân thủ PEP8, sử dụng Black để format, Ruff để linter, bắt buộc có Type Hinting.

* Error Handling: Mọi lệnh gọi API ra ngoài internet (Gemini) bắt buộc bọc trong try-except và có logic Failover gọi về Local LLM (Ollama).

* Logging: Ghi log có cấu trúc (Structured Logging), tránh ghi liên tục lên SSD (chống mòn ổ cứng).

---

## 7. SECURITY & TESTING POLICY

* Security: Áp dụng NTFS Permissions nghiêm ngặt (secret/ thư mục chỉ dành cho Administrators). Quản lý secrets qua biến môi trường (.env), không commit API keys. Sử dụng MQTT Authentication & TLS. Ưu tiên Rootless Container.

* Testing: Mã nguồn sinh ra phải đi kèm Unit Test (pytest). Có kịch bản Mock MQTT cho IoT và Hardware Simulation.

---

## 8. STRICT AI GUARDRAILS (LỆNH CẤM CHO AI)

* AI Agent MUST NEVER (Tuyệt đối không được):

* Xóa file hiện có hoặc đổi tên thư mục.

* Chỉnh sửa nội dung các tệp ADR (Architecture Decision Records).

* Đề xuất hoặc cài đặt các dependencies cồng kềnh (Elasticsearch, K8s, PostgreSQL, RabbitMQ).

* Thay đổi API Contract mà không viết code migration.

* Vượt quá cấu hình RAM của RESOURCE_PROFILE hiện tại.