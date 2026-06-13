# 📘 Hướng Dẫn Định Tuyến Tài Liệu Kiến Trúc (Architecture Routing Guide)

> *"Sự rành mạch của tài liệu quyết định sự sống còn của một hệ thống phức tạp. Tại RFL Meta-OS, chúng ta phân định rạch ròi giữa Bản quy hoạch thành phố (Vĩ mô) và Bản vẽ thi công tòa nhà (Vi mô)."*

Tài liệu này hướng dẫn các Kỹ sư, Mentor và Người đóng góp (Contributors) vị trí chuẩn xác để lưu trữ các bản thiết kế kiến trúc, nhằm đảm bảo nguyên tắc **Kháng lỗi phân tán**: Các phân hệ (Submodules) phải có khả năng sinh tồn độc lập.

---

## 🧭 Quy Tắc Tối Thượng: "Vĩ mô ở Gốc - Vi mô ở Biên"

Trước khi tạo một tài liệu kiến trúc mới, hãy đặt câu hỏi: 
**"Tài liệu này mô tả sự kết nối giữa các phân hệ (A kết nối B), hay mô tả cấu trúc bên trong của một phân hệ (Ruột của A)?"**

### 1. Nếu là "Sự kết nối" ➔ Lưu tại Thư mục Gốc (`docs/04-architecture/`)
Đây là kho lưu trữ các **Tầm nhìn Vĩ mô (Macro-Architecture)**. Nó mô tả toàn cảnh cách hệ thống RFL giao tiếp với nhau.

* **Đối tượng đọc:** Kiến trúc sư trưởng, Nhà quản lý, Đối tác nhượng quyền.
* **Loại tài liệu được phép lưu tại đây:**
    * **Kiến trúc Tổng thể:** Bản vẽ mặt bằng trạm container, vị trí vật lý của thiết bị.
    * **Sơ đồ Tích hợp (Integration):** Cấp nguồn từ mạch năng lượng mặt trời (`submod-energy`) sang Mini-PC (`submod-intelligence`).
    * **Cấu trúc Mạng (Network Topology):** Sơ đồ mạng LAN, luồng phát Wi-Fi nội bộ.
* **Ví dụ thực tế:** `oea-technical-architecture.md` (Kiến trúc 3 lớp bao trùm toàn hệ thống).

### 2. Nếu là "Cấu trúc bên trong" ➔ Lưu tại Biên (`submod-[tên-phân-hệ]/docs/`)
Đây là kho lưu trữ các **Bản vẽ Thi công Vi mô (Micro-Architecture)**. Nó mô tả chi tiết kỹ thuật cốt lõi. Nếu tách riêng Submodule này ra khỏi RFL, bộ tài liệu này vẫn đủ để hệ thống đó chạy độc lập.

* **Đối tượng đọc:** Kỹ sư phần cứng, Kỹ sư phần mềm, Lập trình viên.
* **Loại tài liệu được phép lưu tại đây:**
    * **Sơ đồ Thuật toán & Mã nguồn:** Luồng hoạt động của API, cấu trúc Local RAG, kịch bản Python.
    * **Cơ sở dữ liệu (Database Schema):** Cấu trúc bảng Vector DB, Metadata YAML.
    * **Bản vẽ Phần cứng (Schematics):** File mạch in Altium, sơ đồ chân (Pinout) vi điều khiển.
* **Ví dụ thực tế:** Cấu trúc kho dữ liệu DIKW-L phải nằm ở `submod-intelligence/docs/`.

---

## ⚖️ Bảng Đối Chiếu Nhanh (Quyết Định Lưu Trữ)

Hãy dùng bảng này để ra quyết định nhanh khi chuẩn bị `git commit`:

| Tính chất tài liệu | Vị trí lưu trữ chuẩn xác | Ví dụ cụ thể |
| :--- | :--- | :--- |
| **Sơ đồ khối bao trùm ≥ 2 Trụ cột** | `docs/04-architecture/` | Sơ đồ luồng Giao thức 84/16 toàn trạm. |
| **Cấu trúc thư mục mã nguồn** | `submod-*/docs/` | Giải thích file `persona_agent.py` làm gì. |
| **Giao thức mạng, băng thông chung** | `docs/04-architecture/` | Băng thông và cơ chế cập nhật Sneakernet (USB). |
| **Sơ đồ chân IC, Board mạch Altium** | `submod-*/docs/` | Thiết kế Carrier Board cho hệ xe tự hành. |

> **⚠️ CẢNH BÁO:** Tuyệt đối không lưu các tài liệu code snippet, cấu trúc thư mục code cục bộ hay hướng dẫn gỡ lỗi phần mềm vào thư mục `docs/04-architecture/` của Root Repo. Hãy trả nó về đúng Submodule tương ứng.