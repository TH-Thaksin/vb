# TÓM TẮT VĂN BẢN: CHUẨN HOÁ GÓI CƯỚC BRCĐ THÁNG 07/2026

> **Số VB:** 4040/VNPT VNP-SP — Ngày 25/6/2026
> **Ký:** KT. Tổng Giám đốc – Phó Tổng Giám đốc **Nguyễn Văn Thường**
> **Gửi:** Các VNPT Tỉnh/Thành phố · Trung tâm Dịch vụ Khách hàng

---

## 1. MỤC TIÊU

- Tối ưu và chuẩn hóa danh mục gói cước BRCĐ, đơn giản hóa quản lý, vận hành, triển khai sản phẩm.
- Thực hiện nguyên tắc **"một gói cước – một chính sách giá – một quy trình quản lý – một danh mục dữ liệu"** áp dụng toàn mạng.
- Đảm bảo đồng nhất trong tính cước, quản lý sản phẩm và triển khai chính sách kinh doanh.
- Nâng cao hiệu quả quản trị, tạo nền tảng giám sát kinh doanh tập trung.

---

## 2. LỘ TRÌNH TRIỂN KHAI

| Đợt | Thời gian chuyển đổi | Tập thuê bao quy hoạch |
|---|---|---|
| Đợt 1 | 01/7/2026 | Thuê bao đơn lẻ đang PSC có mức cước từ **trên 180.000đ đến 200.000đ** (có VAT) |
| Đợt 2 | 01/8/2026 | Thuê bao đơn lẻ đang PSC có mức cước từ **trên 200.000đ đến 350.000đ** (có VAT) |
| Đợt 3 | 01/9/2026 | Rà soát và quy hoạch các thuê bao đơn lẻ hiện hữu còn lại chưa chuyển đổi |

**Phạm vi:** Toàn quốc

---

## 3. CHÍNH SÁCH QUY HOẠCH GÓI CƯỚC ĐƠN LẺ

### 3.1 Chuẩn hóa chính sách gói cước (Tập ĐL A và ĐL B)

**Nguyên tắc thực hiện:**
- Khai báo lại các MuccuocTB_ID theo danh sách gói cước chuẩn.
- Chuyển đổi MuccuocTB_ID cũ sang MuccuocTB_ID mới tương ứng.
- **OFF** các MuccuocTB_ID cũ theo danh sách.
- Thuê bao dùng gói tích hợp có thành phần GreenNet (Home Net 1/Home Net 2) nhưng khai báo chưa đầy đủ → chuyển đổi về gói Home Net 1/Home Net 2 đủ thành phần Fiber + GreenNet.
- Thuê bao tập ĐL3 có MuccuocTB_ID cũ **≤ mức giá chuẩn** → quy hoạch về MuccuocTB_ID mới.
- Thuê bao tập ĐL3 có MuccuocTB_ID cũ **> mức giá chuẩn** → **giữ nguyên**, không quy hoạch.

### 3.2 Quy hoạch gói cước hiện hữu về danh mục chuẩn hóa

**Thời gian:** 01/7/2026 – 01/9/2026 | Phân chia thành **17 nhóm thuê bao** (ĐL1 – ĐL17)

**Bảng gói cước thực hiện quy hoạch:**

| STT | Chính sách gói | Tốc độ | Hàng tháng | Gói 3 tháng | Gói 6 tháng | Gói 12/13 tháng |
|---|---|---|---|---|---|---|
| 1 | Home S2 | 300 Mbps | 190.000đ | 570.000đ | 1.140.000đ | 2.280.000đ |
| 2 | Home S3 | 400 Mbps | 200.000đ | 600.000đ | 1.200.000đ | 2.400.000đ |
| 3 | Home S4 | 450 Mbps | 210.000đ | 630.000đ | 1.260.000đ | 2.520.000đ |
| 4 | Home S5 | 500 Mbps | 220.000đ | 660.000đ | 1.320.000đ | 2.640.000đ |
| 5 | Home S6 | 500ULM Mbps | 300.000đ | 900.000đ | 1.800.000đ | 3.600.000đ |
| 6 | Home S7 | 1000 Mbps | 330.000đ | 990.000đ | 1.980.000đ | 3.960.000đ |

### 3.3 Triển khai quy hoạch thuê bao chủ động tại địa bàn

**Thời gian:** 01/7/2026 – 15/8/2026

**Đối tượng:** Thuê bao hiện hữu dùng gói đơn lẻ cần quy hoạch nhưng **chưa có gói chuẩn hóa tương ứng** (Tập ĐL S/W).

**Nguyên tắc khuyến nghị Upsale/Cross Sell:**
- Gói tư vấn phải có mức cước **cao hơn** gói hiện tại (ưu tiên thành phần doanh thu Fiber cao hơn).
- Gói tư vấn có **tốc độ cao hơn** hoặc thêm dịch vụ tích hợp (Bảo mật, MyTV, Mesh, Camera…).
- Khu vực có hạ tầng XGSPON: tư vấn lợi ích công nghệ XGSPON.
- Khi chuyển sang gói mới: **chỉ áp dụng chính sách giá hiện hành**, không giữ khuyến mãi/giảm giá cục bộ cũ.

> Từ 01/9/2026: Thuê bao còn lại chưa tư vấn/chuyển đổi → TCT thực hiện quy hoạch theo nguyên tắc chương trình chuyển đổi.

---

## 4. NGUYÊN TẮC CHUYỂN ĐỔI CHUNG

- Tất cả thuê bao trả sau và trả trước hết hạn ĐTC khi chuyển sang chính sách mới: **không được áp dụng chính sách cũ** (khuyến mãi, giảm giá cục bộ…), chỉ áp dụng chính sách giá quy hoạch mới.
- Thuê bao đang dùng **IP tĩnh** → quy hoạch sang gói cước cho phép gán IP tĩnh tương ứng.
- Thuê bao đang dùng **gói add-on** (GreenNet, Family Safe, STB, Mesh, Cam, MyTV…) → giữ nguyên trạng thái.
- Thuê bao đã quy hoạch sang gói mới → **không được chuyển về gói cũ**.
- Tốc độ sau chuyển đổi **cao hơn** tốc độ cũ.

**Thuê bao trả sau:** Dừng gia hạn chu kỳ cũ, áp dụng gói mới.

**Thuê bao trả trước:**
- Đang trong giai đoạn trả trước → tiếp tục dùng đến hết chu kỳ, sau đó chuyển sang chính sách mới. *(Lưu ý: Không chuyển đổi các thuê bao chu kỳ dài đã có biến động).*
- Hết hạn ĐTC → chuyển đổi về gói quy hoạch mới, đồng bộ với chương trình GHTT.

**Đồng bộ vào kịch bản GHTT:**
- Hệ thống tự lưu gói gia hạn tiếp theo là gói mới.
- SMS thông báo GHTT theo giá cước mới.
- Khách hàng đồng ý ĐTC: hiển thị số tiền và mã QR theo gói mới.
- Khách hàng trả sau hàng tháng: hệ thống chuyển về mã gói mới.
- Trường hợp khác: Điện thoại viên tư vấn xử lý.

---

## 5. TỔ CHỨC TRIỂN KHAI

### 5.1 Lộ trình chuyển đổi chi tiết

| Nội dung | Đợt 1 | Đợt 2 | Đợt 3 |
|---|---|---|---|
| VNP gửi tập thuê bao dự kiến xuống địa bàn rà soát | 19/6/2026 *(Đã thực hiện)* | Trước 10/7/2026 | Trước 10/8/2026 |
| VNP tổng hợp phản ánh, Whitelist/Blacklist từ địa bàn | 24/6/2026 | 20/7/2026 | 20/8/2026 |
| VNP triển khai truyền thông trên các điểm chạm KH | 24/6/2026 | 24/7/2026 | 24/8/2026 |
| Thực hiện chuyển đổi trả sau hàng tháng & trả trước theo điều kiện cụ thể | 01/7/2026 | 01/8/2026 | 01/9/2026 |
| Chuyển đổi tập thuê bao trả trước còn lại (gia hạn không thành công, tạm ngưng…) | 01/8/2026 | 01/9/2026 | 01/10/2026 |

### 5.2 Kịch bản đi kèm

- **Phụ lục 03:** Kịch bản truyền thông
- **Phụ lục 04:** Kịch bản xử lý khiếu nại / xử lý khủng hoảng
- **Phụ lục 05:** Kịch bản CTHĐ Gia hạn trả trước

### 5.3 KPI điều hành

| STT | Tên chỉ số (KPI) | Mục tiêu 2026 |
|---|---|---|
| 1 | Tỷ lệ thuê bao chuyển đổi chạm truyền thông | 100% |
| 2 | Số lượng thuê bao dự kiến chuyển đổi thành công | 100% |
| 3 | Tỷ lệ ngưng PSC/Thuê bao PSC | Theo kế hoạch TCT giao |
| 4 | Tỷ lệ thu cước theo hóa đơn tháng | Theo kế hoạch TCT giao |
| 5 | Tỷ lệ gia hạn tháng T/T+1 | Theo kế hoạch TCT giao |
| 6 | Tỷ lệ gia hạn gói đơn lẻ hiện hữu áp dụng chính sách giá gói cũ trước quy hoạch | **0%** |

---

## 6. QUẢN TRỊ RỦI RO

### Rủi ro 1: Lộ trình chuyển đổi thuê bao hiện hữu khó khăn

*Nguyên nhân:* Nhiều thuê bao đang hưởng ưu đãi giảm giá cục bộ, giá thấp hơn giá ban hành.

**Giải pháp:**
- VNPT T/TP rà soát chính sách cục bộ, xây dựng kế hoạch truyền thông và chăm sóc KH trước khi chuyển đổi.
- Giám sát, đánh giá định kỳ tỷ lệ chuyển đổi, khiếu nại, rời mạng, hiệu quả doanh thu.
- Tăng cường đào tạo lực lượng bán hàng, giao dịch viên, nhân viên kỹ thuật về kịch bản tư vấn và xử lý phản đối.

### Rủi ro 2: Thuê bao Fiber hủy, nợ cước tăng

**Giải pháp:**
- VNPT T/TP xây dựng kế hoạch truyền thông, chăm sóc KH, thay thế thiết bị ONT/STB để đảm bảo chất lượng dịch vụ.
- Xây dựng chính sách đối ứng với đối thủ cạnh tranh để giữ KH, duy trì tỷ lệ gia hạn tái ký.
- Theo dõi chặt chẽ hoạt động đối thủ cạnh tranh.
- TCT cử nhân sự giám sát trực tiếp tại địa bàn có tỷ lệ chuyển đổi cao.

### Rủi ro 3: Tỷ lệ gia hạn sau chuyển đổi thấp

**Giải pháp:**
- TCT theo dõi, đánh giá tỷ lệ gia hạn trên tập chuyển đổi, điều chỉnh kịch bản chăm sóc đối với tập thuê bao gia hạn trả trước.

---

## 7. PHỐI HỢP THỰC HIỆN

### 7.1 VNPT-VinaPhone (TCT)

- Chủ trì xây dựng sản phẩm/gói cước/chính sách giá bán; ban hành văn bản, quy trình.
- Chủ trì xây dựng kịch bản bán hàng, truyền thông, đào tạo tập huấn cho VNPT T/TP.
- Chủ trì đôn đốc, theo dõi, giám sát, đánh giá công tác triển khai toàn quốc.
- Cập nhật thông tin hệ thống hỗ trợ các kênh; giám sát thị trường và đối thủ cạnh tranh.
- Xử lý các vấn đề kỹ thuật phát sinh trong quá trình triển khai.

### 7.2 VNPT-IT

- Phối hợp khai báo gói cước theo yêu cầu và tiến độ.
- Phối hợp thực hiện quy hoạch gói cước trên hệ thống.

### 7.3 Các VNPT T/TP

- Chịu trách nhiệm trước TCT về triển khai chuẩn hóa gói cước trên địa bàn.
- Rà soát toàn bộ thuê bao đang hưởng ưu đãi, chiết khấu, chính sách cục bộ; báo cáo TCT.
- **Không tự ý khai báo mới, chỉnh sửa hoặc thay đổi thông số gói cước hiện hữu trên hệ thống.**
- **Không cung cấp cho KH đăng ký mới hoặc KH hiện hữu chuyển vào các gói ngoài quy hoạch.**
- Rà soát, quản lý chặt chẽ việc áp dụng chính sách giá cước; phát hiện và xử lý kịp thời các trường hợp sai chính sách.
- Thường xuyên theo dõi, đánh giá, báo cáo tiến độ triển khai, tình hình khiếu nại, tỷ lệ rời mạng.
- Đảm bảo **100% CBCNV** nắm được nội dung để truyền thông đến KH.
- Chủ động triển khai chiến dịch tư vấn KH chuyển đổi sang gói mới/chuẩn hoá.

---

## 8. PHỤ LỤC 01 – KẾ HOẠCH CHUYỂN ĐỔI GÓI BRCĐ ĐƠN LẺ

### Đợt I – Thực hiện 01/7/2026 (Tập ĐL A)

| Tên Tập | Tên gói cũ | Mức cước cũ | Tốc độ | Tổng TB | Gói chuẩn hoá | Giá gói |
|---|---|---|---|---|---|---|
| ĐL A | Home Sẻ chia | < 90.000đ | 100 Mbps | 2.999 | Home Sẻ chia | 90.000đ |
| ĐL A | Home Yêu thương | < 100.000đ | 120 Mbps | 11.284 | Home Yêu thương | 100.000đ |
| ĐL A | Home Hạnh phúc | < 110.000 / < 130.000đ | 150 Mbps | 24.034 | Home Hạnh phúc | 110.000/130.000đ |
| ĐL A | Home Net 1 | < 165.000đ | 200 Mbps | 524.343 | Home Net 1 | 165.000đ |
| ĐL A | Home Net 2 | < 180.000 / < 220.000đ | 300 Mbps | 161.700 | Home Net 2 | 180.000/220.000đ |
| ĐL A | Home 3 Super | < 195.000 / < 230.000đ | 300 Mbps | 18.755 | Home 3 Super | 195.000/230.000đ |
| ĐL 1 | Các gói khác Arpu 180K–190K, ≤300 Mbps | 180–190K | ≤ 300 Mbps | 191.465 | Home S2 | 190.000đ |
| ĐL 2 | Các gói khác Arpu 190K–200K, ≤300 Mbps | 190–200K | ≤ 300 Mbps | 19.256 | Home S3 | 200.000đ |

### Đợt II – Thực hiện 01/7/2026 đến 15/8/2026 (Tập ĐL B)

| Tên Tập | Tên gói cũ | Mức cước cũ | Tốc độ | Tổng TB | Gói chuẩn hoá | Giá gói |
|---|---|---|---|---|---|---|
| ĐL B | Home Net 3 | < 209.000 / < 249.000đ | 500 Mbps | 19.388 | Home Net 3 | 209.000/249.000đ |
| ĐL B | Home Net 4 | < 219.000 / < 259.000đ | 1000 Mbps | 20.502 | Home Net 4 | 219.000/259.000đ |
| ĐL B | Home Net 5 | < 249.000 / < 289.000đ | 1000 Mbps | 2.343 | Home Net 5 | 249.000/289.000đ |
| ĐL B | Home Net 6 | < 350.000 / < 390.000đ | 1000 Mbps | 765 | Home Net 6 | 350.000/390.000đ |
| ĐL B | Home Net 7 | < 279.000 / < 329.000đ | 1000 Mbps | 7.354 | Home Net 7 | 279.000/329.000đ |
| ĐL B | Home 4 Super | < 210/230/259.000đ | 1000 Mbps | 6.485 | Home 4 Super | 210/230/259.000đ |
| ĐL B | Home 5 Super | < 260.000 / < 300.000đ | 1000 Mbps | 11.603 | Home 5 Super | 260.000/300.000đ |
| ĐL B | Home 2_2021 | < 180.000 / < 210.000đ | 300 Mbps | 225.432 | Home 2_2021 | 180.000/210.000đ |
| ĐL B | Home 1_2025 | < 180.000 / < 220.000đ | 300 Mbps | 387.514 | Home 1_2025 | 180.000/220.000đ |
| ĐL B | Home 2_2025 | < 240.000 / < 280.000đ | 500 Mbps | 54.305 | Home 2_2025 | 240.000/280.000đ |
| ĐL B | Home 3_2025 | < 280.000 / < 320.000đ | 1000 Mbps | 5.288 | Home 3_2025 | 280.000/320.000đ |

### Tập ĐL S – Chuyển địa bàn tư vấn (không quy hoạch tự động)

Các gói cước Arpu từ 240K–350K, ≤300–1000 Mbps (tổng số TB nhỏ lẻ từng nhóm)

### Tập ĐL W – Chưa quy hoạch, giữ nguyên mức giá

Các gói cước Arpu Fiber từ **350K trở lên** (350K–trên 500K, ≤1000 Mbps) → Chuyển địa bàn chủ động quy hoạch, chuyển đổi.

---

## 9. PHỤ LỤC 02 – ĐIỀU KIỆN CÁC NHÓM CHUYỂN ĐỔI (ĐL1–ĐL17)

Tất cả 17 nhóm đều áp dụng cùng cấu trúc điều kiện:

**Điều kiện bao gồm:**
- Thuê bao BRCĐ KHCN, đang dùng gói Internet **đơn lẻ** (không tham gia gói đa dịch vụ).
- Mức cước gói và doanh thu Fiber thành phần kỳ t-1 trong khoảng quy định của từng nhóm.

**Không bao gồm:**
- Thuê bao KHDN hoặc KHDN dùng gói KHCN.
- Thuê bao dùng thử.
- Một số gói cước đặc thù được loại trừ ở từng nhóm (ghi cụ thể tại PL02).

| Nhóm | Mức cước (có VAT) | Thời gian |
|---|---|---|
| ĐL1 | 180.000đ < ĐL1 ≤ 190.000đ | 01/7/2026 |
| ĐL2 | 190.000đ < ĐL2 ≤ 200.000đ | 01/7/2026 |
| ĐL3 | 200.000đ < ĐL3 ≤ 210.000đ | 01/8/2026 |
| ĐL4 | 210.000đ < ĐL4 ≤ 220.000đ | 01/8/2026 |
| ĐL5 | 220.000đ < ĐL5 ≤ 230.000đ | 01/8/2026 |
| ĐL6 | 230.000đ < ĐL6 ≤ 240.000đ | 01/8/2026 |
| ĐL7 | 240.000đ < ĐL7 ≤ 250.000đ | 01/8/2026 |
| ĐL8 | 250.000đ < ĐL8 ≤ 260.000đ | 01/8/2026 |
| ĐL9 | 260.000đ < ĐL9 ≤ 270.000đ | 01/8/2026 |
| ĐL10 | 270.000đ < ĐL10 ≤ 280.000đ | 01/8/2026 |
| ĐL11 | 280.000đ < ĐL11 ≤ 290.000đ | 01/8/2026 |
| ĐL12 | 290.000đ < ĐL12 ≤ 300.000đ | 01/8/2026 |
| ĐL13 | 300.000đ < ĐL13 ≤ 310.000đ | 01/8/2026 |
| ĐL14 | 310.000đ < ĐL14 ≤ 320.000đ | 01/8/2026 |
| ĐL15 | 320.000đ < ĐL15 ≤ 330.000đ | 01/8/2026 |
| ĐL16 | 330.000đ < ĐL16 ≤ 340.000đ | 01/8/2026 |
| ĐL17 | 340.000đ < ĐL17 ≤ 350.000đ | 01/8/2026 |

---

## 10. PHỤ LỤC 03 – KỊCH BẢN TRUYỀN THÔNG

### Kế hoạch truyền thông

**Thời gian:** Giai đoạn 1: 24/6/2026 · Giai đoạn 2: 24/7/2026 · Giai đoạn 3: 24/8/2026

**Định hướng nội dung:**
- Minh bạch, dễ hiểu, nhất quán trên tất cả điểm chạm KH.
- Truyền thông thân thiện, thuyết phục: lý do điều chỉnh là tăng tốc độ – tăng trải nghiệm, bảo mật.
- Tập trung hỗ trợ KH chuyển đổi thuận tiện, hạn chế rủi ro tiêu cực.

**Kênh thực hiện:**
- Tập TB trả sau: SMS theo lịch **D-5**
- Tập TB trả trước: Theo chương trình Gia hạn tái ký
- TB nội mạng: SMS Broadcast, Push app, Callbot
- TB ngoại mạng: Callbot, Push app

### Xử lý khiếu nại theo 3 cấp độ

| Cấp độ | Đối tượng | Kênh/Điểm chạm | Mục tiêu |
|---|---|---|---|
| Cung cấp thông tin | KH yêu cầu hỗ trợ thông thường | Tổng đài, Chat Online, NVKD, NVKT, Seeding | Giải thích rõ ràng, minh bạch |
| Thuyết phục | KH có phản ứng, không đồng ý chính sách | Tổng đài, Chat Online, NVKD, NVKT | Giải thích lợi ích, đề xuất gói thay thế, bổ sung ưu đãi |
| Khiếu nại/Khủng hoảng | KH phản ứng gay gắt, cương quyết không đồng ý, yêu cầu hủy mạng | Tổng đài, Chat Online, NVKD, NVKT | Trấn an, chuyển tuyến đúng quy trình |

### Kịch bản giải đáp phản ánh khiếu nại (trích chính)

| Tình huống | Gợi ý trả lời |
|---|---|
| Tại sao giá cước tăng? | Nâng cấp tốc độ từ xxMbps lên yyMbps; chính sách giá theo tốc độ mới |
| KH không nhận được thông báo thay đổi | Đã thông tin qua SMS, Zalo, web, NVKD địa bàn; thông tin có thể chưa kịp thời |
| Tại sao Viettel/FPT không tăng mà VNPT tăng? | Gói FPT/Viettel chỉ 300Mbps; gói KH đang dùng tốc độ cao hơn, chi phí tương đương |
| Giá tăng nhưng chất lượng không tốt hơn | VNPT cam kết nâng cấp tốc độ và độ ổn định; gọi 18001166 khi cần hỗ trợ |
| KH đe dọa hủy dịch vụ/chuyển mạng | Nhấn mạnh VNPT là nhà mạng tốc độ tốt nhất; tính ra ~5-6K/ngày |
| Có giữ ưu đãi giảm giá cũ không? | Không; chính sách khuyến mãi cũ không được giữ; nhưng tốc độ sau chuyển đổi cao hơn |
| KH lâu năm tại sao không giữ giá ưu đãi? | Nguyên tắc "một gói cước, một chính sách giá" cho toàn mạng |
| IP tĩnh có bị mất không? | Không; được chuyển sang gói mới cho phép gán IP tĩnh tương ứng |
| Đã đóng trước 6/12 tháng có phải đóng thêm? | Không; tiếp tục dùng hết chu kỳ hiện tại, sau đó mới áp dụng chính sách mới |
| Dịch vụ MyTV, Camera, Mesh có bị ảnh hưởng? | Không; các gói add-on giữ nguyên trạng thái đang sử dụng |
| Tôi đang dùng giá thấp, tại sao tăng? | Chuẩn hóa toàn quốc – đảm bảo tính đồng nhất và công bằng cho mọi KH |

---

## 11. PHỤ LỤC 04 – ĐỒNG BỘ KỊCH BẢN CTHĐ GIA HẠN TRẢ TRƯỚC

### Kịch bản khuyến nghị gói cước

| Tình huống | Phương án xử lý | Định hướng gói cước |
|---|---|---|
| KH đồng ý chuyển sang gói khuyến nghị khác chính sách mới | Thực hiện theo yêu cầu KH | Theo nhu cầu KH và khuyến nghị Cross sale |
| KH đồng ý chuyển sang chính sách mới | Chuyển đổi theo chính sách mới | Home S2 / Home S3 |
| KH từ chối đóng trước cước theo chính sách mới | Ghi nhận, chuyển phiếu xuống VNPT TTP xử lý | Home S2 / Home S3 |

### Cấu trúc kịch bản OB (trích chính)

- **Mở đầu:** Chào, giới thiệu, xác nhận thuê bao theo kịch bản hiện hành.
- **Đo lường độ hài lòng:** Hỏi thăm chất lượng dịch vụ, thái độ phục vụ.
- **Thông báo, tư vấn và mời KH GHTT:** Thông báo kết thúc chu kỳ, nêu lợi ích gói mới, mời gia hạn.
- **Thông báo số tiền và thời hạn:** Ưu tiên thanh toán qua LinkQR; hướng dẫn các kênh thanh toán khác.
- **Xử lý phản ứng KH:** Theo kịch bản OB 3 mức (Thuyết phục → Mời offer → Chuyển phiếu gặp trực tiếp).
- **Kết thúc:** Chốt nội dung, cảm ơn KH, chào theo kịch bản hiện hành.

---

*Tài liệu tóm tắt từ 2 file gốc: `1_VB_huong_dan_quy_hoạch_gói_cước_BRCĐ_hiện_hữu_2.pdf` và `PL huong dan quy hoạch gói cước BRCĐ hiện hữu (2).pdf`*
*Ngày tóm tắt: 29/06/2026*
