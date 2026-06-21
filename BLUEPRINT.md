# 🏗️ RFL META-OS: TECHNICAL BLUEPRINT 
*(Bản Thiết Kế Kỹ Thuật Tổng Thể & Hướng Dẫn Triển Khai)*

**Ánh xạ tài liệu:** Tệp này đóng vai trò là xương sống kiến trúc, mọi mục con bên trong sẽ trỏ link trực tiếp đến các tệp CAD, Code, Configuration nằm trong 4 phân hệ Submodule tương ứng của Repository.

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

## 2. LỚP MẠNG & VIỄN TRẮC IOT (Ánh xạ: `/submod-engineering/edge-nodes/`)
*Mô tả mạch máu truyền thông nội bộ và hệ thống thu thập dữ liệu biên.*

* **2.1. Kiến trúc Mạng Local (Network Topology):**
  * **Sơ đồ phân chia VLAN nội bộ:** VLAN 10 (IoT/Sensors), VLAN 20 (Camera/AI), VLAN 30 (Học viên/PC). Không phụ thuộc Internet ngoài.
  * **Cấu hình IP:** Quy hoạch IP tĩnh và dải DHCP cho các Node vật lý.
* **2.2. Ma trận Cảm biến & Cơ cấu chấp hành (Sensors & Actuators):**
  * **Sơ đồ đi dây viễn thông:** Chuẩn giao tiếp RS485/Modbus RTU cho Power Meter và cảm biến môi trường.
  * **Bản vẽ mạch in & Pinout:** PCB Layout và sơ đồ chân cho khối điều khiển cửa ESP32 + RFID.
* **2.3. Tiền xử lý Nhiễu tại Biên (Edge Pre-processing):**
  * **Thuật toán lọc nhiễu tín hiệu:** Xử lý Analog/Modbus (ví dụ: Công thức tính toán và code C++ trên ESP32 để ép nhiễu dòng 1.25A ảo về dòng tĩnh 0.10A thực tế).

## 3. LỚP HẠ TẦNG EDGE AI & DỮ LIỆU (Ánh xạ: `/submod-intelligence/`)
*Cấu trúc triển khai "Bộ não" điện toán ngay tại trạm.*

* **3.1. Cấu hình Phần cứng Edge Node (Compute Specs):**
  * **Thông số máy chủ cục bộ (Bare-metal):** Yêu cầu CPU, GPU VRAM, và IOPS của ổ cứng NVMe.
* **3.2. Kiến trúc Pipeline Local RAG:**
  * **Vector Database:** Schema thiết kế và script khởi tạo Milvus/Qdrant qua Docker.
  * **Document Ingestion:** Script Python tự động phân tách (chunking) và nhúng (embedding) các tệp PDF giáo trình nội địa vào Vector DB.
* **3.3. Triển khai Small Language Models (SLMs):**
  * **Tệp cấu hình:** `docker-compose.yml` để khởi chạy Ollama hoặc vLLM.
  * **Thông số Quantization:** Áp dụng chuẩn GGUF 4-bit cho Llama/Gemma để tối ưu hóa việc ăn RAM của hệ thống.

## 4. LỚP ĐIỀU PHỐI VÀ TỰ ĐỘNG HÓA (Ánh xạ: `/submod-process/`)
*Cách thức các service giao tiếp và tạo ra kịch bản không người lái (Zero-Manpower).*

* **4.1. Meta-OS Core Architecture:**
  * **Sơ đồ giao tiếp API:** Luồng tín hiệu từ phần cứng (ESP32) -> MQTT Broker -> Node-RED -> Home Assistant.
* **4.2. Sơ đồ Khối Logic Tự động hóa (Node-RED Flows):**
  * **Kịch bản 1 (Access Control):** Cấp quyền RFID -> Gửi JSON Payload -> Kích hoạt Rơ-le số 1-12.
  * **Kịch bản 2 (Failsafe Nhiệt độ):** Check thông số Temp > 35°C -> Kích hoạt Script Shutdown an toàn cho Edge AI -> Ngắt CB tổng.
* **4.3. Quản trị Container & Cập nhật từ xa (OTA & MLOps):**
  * **Tự động hóa:** Script pull image mới từ Local Git Registry khi có bản cập nhật hệ điều hành.

## 5. LỚP ĐỘNG CƠ SƯ PHẠM (Ánh xạ: `/submod-intelligence/adaptive-intelligence/`)
*Mã hóa phương pháp giáo dục thành các tham số hệ thống.*

* **5.1. Kiến trúc Cấu hình System Prompt:**
  * **Nhân cách AI:** Cấu trúc thư mục chứa tệp `.txt` hoặc `.json` định nghĩa persona.
  * **Tham số (Parameters):** Quy định mức độ Temperature/Top-P để AI vừa logic vừa tạo ra các "lỗi có chủ đích" (Socratic Fault-Injection).
* **5.2. API Handshaking:**
  * **Cấu trúc luồng gọi:** Client PC của học viên -> Hệ thống RAG -> LLM Engine với System Prompt đính kèm.

## 6. LỚP DỮ LIỆU TÀI CHÍNH & MINH BẠCH (Ánh xạ: `/submod-process/84-16-allocation/`)
*Thiết kế luồng dữ liệu tự động cho Giao thức 84/16.*

* **6.1. Kiến trúc Tracking Viễn trắc Tài chính:**
  * **Luồng trích xuất dữ liệu:** Node-RED thu thập thời gian Check-in/Check-out của thẻ RFID (Khối Thương mại) -> Nhân với đơn giá (5.000đ/10.000đ) -> Xuất ra file `.csv` cục bộ.
* **6.2. Tích hợp Public Ledger Automation:**
  * **Script Cronjob:** Tự động ẩn danh hóa dữ liệu (xóa UserID, chỉ giữ số tiền và số giờ) -> Commit file `.csv` lên kho lưu trữ cục bộ của phân hệ `84-16-allocation` hoặc đẩy qua API lên Google Sheets để cộng đồng giám sát.
  
![RFL Technical Blueprint](docs/images/rfl-technical-blueprint.png)