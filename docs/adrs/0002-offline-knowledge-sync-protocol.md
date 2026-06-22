# ADR 0002: Giao thức Đồng bộ Tri thức Lai (Hybrid Offline-First Sync)

* **Trạng thái:** Được chấp nhận & Cập nhật (Amended)
* **Ngày khởi tạo:** 2026-06-14
* **Ngày cập nhật (V2):** 2026-06-22
* **Người đề xuất:** Trần Nguyên Hải
* **Phân hệ ảnh hưởng:** `submod-intelligence`, `submod-process`

## 1. Bối cảnh (Context)
Các trạm RFL hoạt động trong môi trường không có internet (Offline-first). Để đảm bảo tính thống nhất của tri thức (Vector DB) và lộ trình học tập trên toàn hệ thống, chúng ta ban đầu sử dụng hoàn toàn phương thức vật lý hóa (Sneakernet). 
Tuy nhiên, phương pháp vật lý thuần túy tạo ra **độ trễ của tri thức** (tri thức thời sự mới không thể cập nhật tức thời). Do đó, kiến trúc cần được nâng cấp để giải quyết độ trễ này mà không phá vỡ nguyên tắc Zero-Defect của môi trường Offline-first.

## 2. Quyết định (Decision)
Nâng cấp từ mô hình Vật lý thuần túy sang **Giao thức Đồng bộ Lai (Hybrid Sync)** với cơ chế Dự phòng kép:

* **Luồng 1: Đồng bộ Nhỏ giọt (OTA Delta Sync):**
  * Giải quyết "Độ trễ tri thức". Trạm sử dụng kết nối viễn thông băng thông thấp (4G/5G) vào khung giờ thấp điểm.
  * Chỉ tải về các tệp tin cực nhỏ (System Prompts, tin tức mới) và nối (append) vào hệ thống.
* **Luồng 2: Đồng bộ Vật lý (Sneakernet - Data Shuttle):**
  * Giữ nguyên thiết kế cốt lõi từ ngày 14/06. Sử dụng USB Flash Drive làm Data Shuttle cho các tệp khổng lồ (LLM Weights, toàn bộ Vector DB).
  * **Cấu trúc dữ liệu:** Định dạng `tar.gz` chứa tri thức từ "Trạm Tri Thức Gốc".
  * **Xác thực:** Bắt buộc đi kèm file `checksum.sha256` để đảm bảo tính toàn vẹn.

## 3. Hệ quả (Consequences)
* **Ưu điểm:** * Giữ vững chủ quyền tri thức và nguyên tắc Zero-Defect (đứt cáp quang trạm vẫn chạy).
  * Tối ưu chi phí băng thông tối đa. 
  * Xóa bỏ hoàn toàn "độ trễ tri thức" nhờ luồng OTA.
* **Nhược điểm:** Phụ thuộc vào yếu tố vật lý và yêu cầu cấu hình bảo mật nghiêm ngặt cho cổng USB tại trạm để tránh mã độc.

## 4. Ghi chú vận hành (Operations)
* Khi một trạm biên cập nhật tri thức thành công (qua USB hoặc OTA), hệ thống sẽ tự động ghi nhật ký vào `submod-process/sync_log.csv` để đối soát phiên bản dữ liệu (Version Control).
* **Failsafe:** Trạm nào có phiên bản tri thức cũ hơn 3 tháng sẽ tự động báo động trên bảng điều khiển để ưu tiên Mentor đến cập nhật vật lý trong đợt tiếp theo.

---

## 5. Mã nguồn Thực thi (Sneakernet Bash Script)
Script tự động hóa quá trình nhận diện USB tại `/knowledge_assets/sync` và xác thực Checksum. Được kích hoạt qua Node-RED khi Mentor quẹt thẻ RFID hợp lệ.

```bash
#!/bin/bash
# ==============================================================================
# RFL META-OS: SNEAKERNET KNOWLEDGE SYNC PROTOCOL (V2)
# ==============================================================================

LOG_FILE="/opt/rfl-meta-os/submod-process/sync_log.csv"
USB_MOUNT_POINT="/knowledge_assets/sync"
VECTOR_DB_DIR="/opt/rfl-intelligence/vectordb/data"

# Ghi log CSV định dạng: Timestamp, Status, Message
log_csv() {
    echo "$(date +'%Y-%m-%dT%H:%M:%S'),$1,\"$2\"" >> "$LOG_FILE"
}

# Mount USB tự động
USB_DEVICE=$(blkid -L RFL_SYNC || true)
if [ -z "$USB_DEVICE" ]; then
    log_csv "ERROR" "Không tìm thấy ổ cứng RFL_SYNC."
    exit 1
fi

mkdir -p "$USB_MOUNT_POINT"
mount "$USB_DEVICE" "$USB_MOUNT_POINT"

# Xác thực Checksum.sha256 (Nguyên tắc Zero-Defect)
cd "$USB_MOUNT_POINT" || exit
if ! sha256sum -c checksum.sha256 --status; then
    log_csv "FATAL" "Dữ liệu USB bị hỏng/giả mạo. Checksum thất bại!"
    umount "$USB_MOUNT_POINT"
    exit 1
fi

log_csv "INFO" "Checksum hợp lệ. Đang tiến hành giải nén tar.gz..."

# Giải nén và nạp tri thức
tar -xzf knowledge_update.tar.gz -C "$VECTOR_DB_DIR/"

log_csv "SUCCESS" "Đồng bộ tri thức vật lý hoàn tất."
cd /
umount "$USB_MOUNT_POINT"

# Gửi tín hiệu hoàn tất cho Node-RED phát loa
mosquitto_pub -h localhost -t "rfl/system/voice" -m '{"message": "Đã cập nhật tri thức thành công."}'
exit 0