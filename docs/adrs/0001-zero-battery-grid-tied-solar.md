# ADR 0001: Áp dụng Năng lượng Tối giản (Điện mặt trời hòa lưới, loại bỏ Pin lưu trữ)

* **Ngày lập:** 2026-05-24
* **Người quyết định:** Ban Quản trị Meta-OS (Trưởng lão quản trị / Kiến trúc sư trưởng)
* **Trạng thái:** **ĐÃ PHÊ DUYỆT (ACCEPTED)**
* **Phân hệ ảnh hưởng:** `submod-engineering` (Hạ tầng vật lý)

---

## 1. Bối cảnh (Context)
Hệ thống Thư viện RF được định hướng nhân rộng theo mô hình tổ ong, hướng tới các vùng nông thôn và khu vực khó khăn. Việc vận hành các trạm thư viện container đòi hỏi nguồn năng lượng ổn định.
Thiết kế năng lượng mặt trời truyền thống (Off-grid hoặc Hybrid) yêu cầu hệ thống pin lưu trữ (Battery Storage) dung lượng lớn. Tuy nhiên, pin lưu trữ mang lại ba gánh nặng khổng lồ:
1.  **Chi phí đầu tư ban đầu (CAPEX) cao**, phá vỡ mục tiêu giáo dục chi phí thấp.
2.  **Tuổi thọ ngắn và chi phí bảo trì (OPEX) lớn**, đi ngược lại triết lý "Tối giản" và tạo gánh nặng cho cộng đồng địa phương.
3.  **Rủi ro môi trường và an toàn cháy nổ** khi vận hành tại các điểm trường mẫu.

## 2. Quyết định (Decision)
Chúng tôi quyết định **loại bỏ hoàn toàn hệ thống pin lưu trữ** khỏi thiết kế trạm Thư viện RF. Cụ thể:
* Sử dụng hệ thống **điện mặt trời hòa lưới (Grid-tied Solar System)** trực tiếp.
* **Điều chỉnh khung giờ vận hành:** Khung giờ mở cửa thư viện và các phiên chạy tải nặng (như sạc robot, chạy server Local RAG) sẽ được thuật toán hệ điều hành điều hướng, đồng bộ hóa với biểu đồ bức xạ mặt trời trong ngày để né khung giờ cao điểm của lưới điện quốc gia.
* Hệ thống Edge AI sẽ tự động phân tích dữ liệu viễn trắc năng lượng để dự báo và tối ưu lịch học/sử dụng thiết bị.

## 3. Hệ quả (Consequences)

### Tích cực (Positive):
* **Giảm đột phá chi phí:** Giảm >50% chi phí hạ tầng năng lượng ban đầu.
* **Bảo trì Zero:** Loại bỏ điểm lỗi (Single Point of Failure) phức tạp nhất là hệ thống pin, giúp các tình nguyện viên và "Chấp sự hỗ trợ" dễ dàng quản lý trạm.
* **Tối ưu dòng tiền:** Khả năng bán điện ngược lại cho lưới (nếu chính sách địa phương cho phép) sẽ đóng góp trực tiếp vào quỹ đạo duy trì theo Giao thức 84/16.

### Tiêu cực & Biện pháp khắc phục (Negative & Mitigation):
* *Hạn chế:* Hệ thống không có điện dự phòng khi lưới điện quốc gia cúp vào ban đêm.
* *Khắc phục:* Chấp nhận giới hạn vật lý này như một tính năng. Áp dụng kiến trúc phần mềm Offline-first: Khi sập nguồn năng lượng hạ tầng, các thiết bị đầu cuối bảo lưu trạng thái hiện tại, chờ khôi phục. Các hoạt động học tập phi điện toán (đọc sách in, thảo luận với Mentor) vẫn tiếp tục diễn ra.

## 4. Đối chuẩn Nguyên tắc (Compliance)
Quyết định này tuân thủ tuyệt đối các nguyên tắc cốt lõi của RF-LIBRARY-META-OS:
* [x] **Nguyên tắc 1:** Hạ tầng Tối giản (Minimalist Infrastructure).
* [x] **Nguyên tắc 4:** Giao thức Sinh tồn (Tối ưu hóa nguồn lực vận hành).
* [x] **Triết lý H.E.I:** Đưa yếu tố Công nghệ (Engineering) lùi lại một bước để giảm gánh nặng vận hành cho Con người (Humanity).