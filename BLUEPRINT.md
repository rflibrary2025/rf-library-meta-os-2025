# 🏗️ RFL META-OS: TECHNICAL BLUEPRINT (REFINED v3.0)

**Ánh xạ tài liệu:** Tệp này đóng vai trò là xương sống kiến trúc, mọi mục con bên trong trỏ link trực tiếp đến các tệp CAD, Code, Configuration nằm trong 4 phân hệ Submodule tương ứng của Repository.

![RFL Technical Blueprint](docs/images/technical-blueprint-cover.png)

---

## 1. LỚP VẬT LÝ & NĂNG LƯỢNG (Ánh xạ: `/submod-engineering/infrastructure/`)
*Mô tả cách thức gia công cơ khí, đi dây và thiết lập năng lượng nền tảng.*

* **1.1. Topology Không gian Container 20ft:**
  * **Bản vẽ CAD mặt bằng (Floor Plan):** Tọa độ tĩnh của 12 trạm PC, khu vực Server Rack, và Hardware Lab.
  * **Hệ thống thông gió & Xử lý nhiệt (Thermal Management):** Tính toán đối lưu không khí trong vỏ thép, vị trí đặt quạt hút/điều hòa để bảo vệ Edge Server.
* **1.2. Sơ đồ Năng lượng Zero-Battery (Solar Grid-Tied):**
  * **Bản vẽ nguyên lý mạch:** Single-Line Diagram (SLD) cho hệ thống Inverter hòa lưới bám tải.
  * **Bảng thông số định mức vật tư (BOM):** Tiết diện dây cáp, chuẩn MC4, công suất tấm pin (Wp).
* **1.3. Thiết kế Tủ điện Trung tâm (Main Distribution Board):**
  * **Sơ đồ đấu nối phân tách:** Mạch AC 220V (Động lực) và DC 24V/5V (Điều khiển).
  * **Vị trí lắp đặt:** Thiết bị đóng cắt (CB, Contactor, RCBO) và khối nguồn Meanwell công nghiệp.

---

## 2. LỚP MẠNG, IOT & ROBOTICS (Ánh xạ: `/submod-engineering/edge-nodes/` & `/robotics-automation/`)
*Mô tả mạch máu truyền thông nội bộ, hệ thống viễn trắc và cơ cấu an toàn cơ điện tử.*

* **2.1. Kiến trúc Mạng Local (Network Topology):**
  * **Sơ đồ phân chia VLAN nội bộ:** VLAN 10 (IoT/Sensors), VLAN 20 (Camera/AI), VLAN 30 (Học viên/PC). Vận hành Offline-First 100%.
  * **Cấu hình IP:** Quy hoạch IP tĩnh và dải DHCP cho các Node vật lý.
* **2.2. Ma trận Cảm biến & Cơ cấu chấp hành (Sensors & Actuators):**
  * **Sơ đồ đi dây viễn thông:** Chuẩn giao tiếp RS485/Modbus RTU cho Power Meter và cảm biến môi trường.
  * **Bản vẽ mạch in & Pinout:** PCB Layout và sơ đồ chân cho khối điều khiển cửa ESP32 + RFID (`container/iot/esp32_door_01`).
* **2.3. Tiền xử lý Nhiễu tại Biên (Edge Pre-processing):**
  * **Thuật toán lọc nhiễu tín hiệu:** Code C++ trên ESP32 ép nhiễu dòng 1.25A ảo về dòng tĩnh 0.10A thực tế chuẩn viễn trắc.
* **2.4. Quy Chuẩn Tự Động Hóa & Robot (Safe Mechatronics):**
  * **Phân định điều khiển xe:** Động cơ xăng bắt buộc duy trì điều khiển thủ công qua cáp truyền; phát triển tự hành (Autonomous) chỉ áp dụng trên nền tảng động cơ điện.
  * **Giao thức Handshake:** Sơ đồ bắt tay tín hiệu song song giữa PLC S7-1200 và cánh tay Robot công nghiệp (Nachi & Mitsubishi).

---

## 3. LỚP HẠ TẦNG EDGE AI & DỮ LIỆU (Ánh xạ: `/submod-intelligence/`)
*Cấu trúc triển khai "Bộ não" điện toán ngay tại trạm theo chuẩn RESOURCE_PROFILE `edge16`.*

* **3.1. Cấu hình Phần cứng Edge Node (Compute Specs):**
  * **Bare-metal Mini PC:** CPU 8-core, 16GB RAM, NVMe SSD (Áp dụng Structured Logging RAM-buffer chống mòn ổ cứng).
* **3.2. Kiến trúc Pipeline Local RAG:**
  * **Vector Database:** **LanceDB** (Cấu hình bộ nhớ tối đa 2.5GB RAM).
  * **Reranker Service:** TEI Reranker (Giới hạn 1.5GB RAM).
  * **Document Ingestion:** Script Python phân tách (chunking) và nhúng (embedding) giáo trình nội địa vào LanceDB.
* **3.3. Triển khai Small Language Models (SLMs):**
  * **Model chỉ định:** **Qwen2.5-7B** qua Ollama (Cấu hình giới hạn 5.0GB RAM).
  * **Tham số bắt buộc:** Bắt buộc thiết lập `OLLAMA_KEEP_ALIVE=1m` trong Docker Compose để dọn dẹp RAM lập tức sau inference.

---

## 4. LỚP ĐIỀU PHỐI VÀ TỰ ĐỘNG HÓA (Ánh xạ: `/submod-process/`)
*Cách thức các service giao tiếp và tạo ra kịch bản vận hành không người lái (Zero-Manpower).*

* **4.1. Meta-OS Core Architecture & MQTT Contract:**
  * **Sơ đồ API Handshake:** Tín hiệu từ ESP32 $\rightarrow$ MQTT Broker $\rightarrow$ Node-RED $\rightarrow$ Home Assistant.
  * **JSON Payload Schema:** Chuẩn hóa theo contract `{"node_id": "...", "timestamp": "...", "status": "...", "payload": {...}}`.
* **4.2. Sơ đồ Khối Logic Tự động hóa (Node-RED Flows):**
  * **Kịch bản 1 (Access Control):** Quẹt thẻ RFID $\rightarrow$ Validate JSON Payload $\rightarrow$ Kích hoạt Rơ-le mở cửa.
  * **Kịch bản 2 (Failsafe Nhiệt độ):** Temp > 35°C $\rightarrow$ Kích hoạt Script Shutdown an toàn cho Edge AI $\rightarrow$ Ngắt CB tổng.
* **4.3. Quản trị Container & Cập nhật Lai (Hybrid Sync - ADR 0002):**
  * **Đồng bộ Offline/Online:** Kịch bản đồng bộ dữ liệu qua USB/Sneakernet khi đứt mạng và tự động sync lên Local Registry khi có kết nối.

---

## 5. LỚP ĐỘNG CƠ SƯ PHẠM SOCRATIC (Ánh xạ: `/submod-humanity/pedagogy/` & `/submod-intelligence/adaptive-intelligence/`)
*Mã hóa phương pháp giáo dục Socratic và triết lý H.E.I thành các tham số hệ thống.*

* **5.1. Khung Nhận Thức Socratic (HUMANITY-PEDAGOGY-001):**
  * Tích hợp Thang nhận thức 6 cấp độ (Doxa $\rightarrow$ Maieutics) làm bộ lọc đánh giá đệ tử.
* **5.2. Cấu hình Agent Persona (`persona_agent.py`):**
  * **Nhân cách AI:** Khởi tạo System Prompt lấy tư tưởng Founder Notes làm gốc.
  * **Socratic Fault-Injection:** Quy định mức Temperature/Top-P để AI chủ động tạo ra các "lỗi biên có chủ đích" kích thích tư duy phản biện.

---

## 6. LỚP DỮ LIỆU TÀI CHÍNH & MINH BẠCH (Ánh xạ: `/submod-process/84-16-allocation/`)
*Thiết kế luồng dữ liệu tự động cho Giao thức Sinh tồn 84/16.*

* **6.1. Tracking Viễn trắc Tài chính:**
  * **Thuật toán phân bổ:** Node-RED thu thập thời gian quẹt thẻ RFID $\rightarrow$ Tính toán công suất/giờ $\rightarrow$ Phân bổ 84% khối thương mại / 16% khối cộng đồng.
* **6.2. Public Ledger Automation:**
  * **Script Cronjob:** Tự động ẩn danh hóa dữ liệu (xóa UserID, giữ lại số tiền và giờ) $\rightarrow$ Commit file `.csv` minh bạch lên repository cục bộ để cộng đồng giám sát.

![RFL Technical Blueprint](docs/images/rfl-technical-blueprint.png)