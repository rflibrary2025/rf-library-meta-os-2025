# 🌍 RFL META-OS: KIẾN TRÚC TỔNG THỂ, CHIẾN LƯỢC PHẦN CỨNG VÀ QUẢN TRỊ TRI THỨC

**Phiên bản:** 1.0.0  
**Trạng thái:** Hệ thống hóa chính thức  
**Tác giả:** Kiến trúc sư Hệ thống RFL & Cộng đồng  

---

> ### *"Tạo ra giá trị học tập lớn nhất trên mỗi watt điện và mỗi đồng chi phí."*
> **— Thước đo Hiệu năng Cốt lõi của RFL Meta-OS —**

Triết lý này định hình mọi quyết định kỹ thuật tại RF Library:
* ⚡ **"Trên mỗi watt điện" (Năng lực Sinh tồn):** Ép bộ não AI (LLM) và hệ điều hành chạy mượt mà trên mức tải tĩnh 15W của các thiết bị Mini-PC tân trang, nuôi sống trực tiếp bằng hệ thống năng lượng mặt trời hòa lưới (Solar Grid-tied) không lưu trữ pin.
* 💰 **"Trên mỗi đồng chi phí" (Tính Phổ cập):** Phá vỡ rào cản tài chính bằng cách sử dụng 100% mã nguồn mở và phần cứng công nghiệp tái vòng đời, biến rác thải điện tử thành "Trái tim Tri thức" cho vùng quê nghèo.
* 🧠 **"Giá trị học tập lớn nhất" (Triết lý H.E.I):** Không đo lường bằng số lượng bài giảng tải về, mà đo lường bằng năng lực tư duy ngược (Socratic), khả năng gỡ lỗi hệ thống thực chiến (Troubleshooting) và kỹ năng điều khiển vạn vật mà học viên làm chủ được.

---

## 🏛️ 1. Chuỗi Chuyển Hóa Vốn Tri Thức (Mô Hình DIKW-L)

Trong hệ sinh thái RFL, phần cứng và sách giấy là tài sản vật lý có xu hướng khấu hao (depreciate), còn **Cơ sở dữ liệu Vector (Vector DB)** kết hợp hệ thống **RAG (Retrieval-Augmented Generation)** là tài sản tri thức có khả năng tích lũy và tăng trưởng giá trị (appreciate) theo thời gian.

### Tiến trình chuyển hóa DIKW-L tại trạm biên:
$$\text{Data} \rightarrow \text{Information} \rightarrow \text{Knowledge} \rightarrow \text{Wisdom} \rightarrow \text{Learning Asset}$$

1. **Dữ liệu (Data):** Hàng ngàn tệp PDF manual thiết bị, sách kỹ thuật nằm rời rạc. Chúng là tài nguyên tĩnh, chưa tạo ra giá trị thực tế.
2. **Thông tin (Information):** Quá trình OCR, làm sạch và băm nhỏ (chunking) dữ liệu cấu trúc.
3. **Tri thức (Knowledge):** Dữ liệu được chuyển đổi thành các chuỗi số toán học (Embeddings) lưu trữ trong cơ sở dữ liệu vector cục bộ (LanceDB/ChromaDB), giúp máy tính hiểu được mối liên hệ ngữ nghĩa giữa các khái niệm kỹ thuật.
4. **Trí tuệ (Wisdom):** Tác tử AI (Socratic Agent) kế thừa bộ gene tư tưởng của các Trưởng lão, không trả lời trực tiếp đáp án mà đặt câu hỏi gợi mở, buộc học viên phải tự tư duy để vượt qua nghịch cảnh kỹ thuật.
5. **Tài sản Học tập (Learning Asset):** Toàn bộ lịch sử gỡ lỗi thực tế (Troubleshooting Logs) của học viên và Mentor được nạp ngược lại hệ thống, biến tri thức cá nhân thành tài sản vĩnh cửu của tổ chức với chi phí biên bằng 0 khi nhân bản sang trạm khác qua USB.

---

## 📂 2. Kiến Trúc "Trung Tâm Trí Tuệ Mở Rộng" (submod-intelligence)

Để dọn đường cho các công nghệ tương lai (Thị giác máy tính, Xử lý giọng nói), cấu trúc phân hệ được thiết kế theo nguyên lý **Phân tách theo Giác quan và Năng lực (Modality Segregation)**:

```text
submod-intelligence/
├── core-engines/          # Động cơ nền tảng (Cấp phát tài nguyên suy luận chung)
│   └── ollama/            # Mô hình ngôn ngữ nhỏ (SLM - Phi3/Qwen) & Embeddings
├── agent-educator/        # Não Đại Trà (AnythingLLM - Web UI cho học viên)
│   └── storage/           # Không gian lưu trữ & Vector DB môn học đại trà
├── agent-specialist/      # Não Chuyên Sâu (PrivateGPT - Headless API cho máy móc)
│   └── storage/           # Tri thức thực chiến, mã lệnh Robot, tài liệu CPS
├── vision-engine/         # [Dự phòng] Xử lý Thị giác Máy tính (OpenVINO, 3D Bin-Picking)
├── speech-engine/         # [Dự phòng] Xử lý Giọng nói (Whisper STT, Điều khiển giọng nói)
├── docker-compose.yml     # Nhạc trưởng điều phối tài nguyên toàn phân hệ
└── README.md              # Cẩm nang hướng dẫn triển khai
```

--- 

**Nguyên lý vận hành "Song Não" (Dual-Brain):**

**Não Đại Trà (agent-educator):** Cấp giao diện Web trực quan tại Port 3001 cho 12 học viên tra cứu lý thuyết, đóng vai trò như một thủ thư ảo.

**Não Chuyên Sâu (agent-specialist):** Hoạt động ẩn (Headless) tại Port 8001, kết nối trực tiếp với Node-RED/HMI thông qua REST API để giải quyết các tác vụ chuyên sâu tốc độ cao như 3D Vision Robot Bin Picking Voice Control mà không bị nghẽn mạch bởi luồng học tập thông thường.

--- 

## 🖥️ 3. Chiến Lược Phần Cứng Biên (Mini-PC Refurbished)
Tiêu chuẩn cấu hình (Hardware Baseline):
CPU: Ưu tiên chip mã 'T' (Intel) hoặc 'GE' (AMD) tiết kiệm năng lượng. TDP giới hạn tối đa 35W.

RAM: Tối thiểu 16GB DDR4 để duy trì không gian nạp mô hình ngôn ngữ nhỏ vào bộ nhớ đệm mà không bị sập hệ thống (OOM).

Storage: SSD NVMe hoặc SATA 3 tối thiểu 512GB nhằm tối ưu hóa tốc độ truy xuất cơ sở dữ liệu vector.

**Quy trình gia cố vật lý cốt lõi:**

Làm sạch & Thay keo tản nhiệt: Đảm bảo hệ thống duy trì mức nhiệt ổn định trong môi trường Container kín khí và bụi bặm ở miền quê, giữ mức tiêu thụ tĩnh ở ngưỡng tối ưu 10-15W.

Thay pin CMOS (Bắt buộc): Thay mới viên pin CR2032. Vì trạm chạy điện mặt trời hòa lưới không lưu trữ, hệ thống sẽ sập nguồn hoàn toàn vào ban đêm. Nếu pin CMOS chết, máy tính mất thời gian thực (System Time), phá hủy toàn bộ tính chính xác của nhật ký đối soát dòng tiền Giao thức 84/16.

Cấu hình BIOS: Bật chế độ Restore on AC/Power Loss -> Power On. Khi bình minh lên, Inverter mặt trời cấp điện trở lại, Mini-PC phải tự động kích hoạt hệ điều hành và các container AI mà không cần con người can thiệp vật lý.

---

## 🛡️ 4. Cơ Chế Quản Trị Dữ Liệu & Bảo Mật Tri Thức (Data Governance)

Hoạt động trong môi trường ngoại tuyến (Offline-first) phi tập trung, tài sản tri thức được bảo vệ bằng mô hình phòng thủ 4 lớp:

**Lớp 1 - Phòng thủ Vật lý:** Mã hóa toàn bộ ổ đĩa lưu trữ bằng công nghệ LUKS trên Linux Server. Nếu ổ cứng bị tháo trộm, dữ liệu hoàn toàn vô nghĩa. Giao thức cập nhật USB (Sneakernet) bắt buộc kiểm tra chữ ký số PGP mới cho phép mount dữ liệu Delta.

**Lớp 2 - Ranh giới Kiến trúc:** Cô lập phân hệ Não Chuyên Sâu (agent-specialist) khỏi mạng người dùng công cộng, chỉ mở cổng kết nối API nội bộ cho Node-RED và thiết bị phần cứng. Thiết lập phân quyền (Role-based) nghiêm ngặt trên agent-educator đối với các bộ dữ liệu thực chiến.

**Lớp 3 - Đóng dấu Tri thức (Prompt Watermarking):** Cấy triết lý H.E.I và phương pháp luận Socrates vào trực tiếp System Prompt của AI. Mọi câu trả lời xuất xưởng từ hệ thống đều mang "nhân cách RFL", tự động lan tỏa thương hiệu và văn hóa đặc trưng của dự án nếu bị copy ra ngoài.

**Lớp 4 - Khế ước Xã hội:** Các Mentor ký kết khế ước đóng góp tri thức vào "Vốn chung" phục vụ mục đích cộng đồng. Trạm trích xuất đúng 16% thặng dư thương mại từ phần 84% để tái đầu tư cơ sở vật chất, tạo niềm tin và ý thức bảo vệ tài sản chung cho toàn bộ học viên tại trạm.

---

## 💎 5. Tầm Nhìn Di Sản Trăm Năm (The Century Legacy)

Khi mọi linh kiện điện tử hao mòn hoặc lỗi thời, RFL để lại những sản phẩm hữu hình trường tồn cùng thời gian:

1. **Hộp Thép Tri Thức:** Khung vỏ trạm Container 12 chỗ ngồi với kiến trúc khí động học tự nhiên và hệ mái solar hòa lưới trở thành một thực thể hạ tầng bền vững tại các bản làng.

2. **Phiến Thạch Anh Khắc Vector DB:** Toàn bộ mã nguồn lõi Meta-OS và cơ sở dữ liệu vector tinh hoa của các Trưởng lão được khắc laser mật độ cao lên phiến thạch anh hoặc gốm chịu nhiệt. Một vật thể vật lý bất tử, có thể cầm nắm, không bị ảnh hưởng bởi từ trường hay độ ẩm, sẵn sàng đặt lên mộ những người sáng lập như một lời tri ân tối thượng về sự tự lực cánh sinh.

3. **Hệ Bàn Máy Thực Chiến Tuần Hoàn:** Bộ khung cơ khí mở tiêu chuẩn tích hợp PLC, HMI và cơ cấu chấp hành chấp nhận mọi linh kiện tái chế từ đời sống, giữ nguyên sơ đồ mạch điện hiệu chuẩn dòng rò tĩnh 0.10A chuẩn xác qua nhiều thế hệ học viên.

4. **Sổ Tay Thực Chiến Bản In:** Bộ cẩm nang in bằng mực kiến trúc trên giấy chống ẩm, lưu giữ bút tích gỡ lỗi thực tế của hàng trăm thế hệ Mentor – một công nghệ lưu trữ có tuổi đời hàng thiên niên kỷ của nhân loại.