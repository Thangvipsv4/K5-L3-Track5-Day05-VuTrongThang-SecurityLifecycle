
# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Bài cá nhân

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1,00 | 0,14 | 0,25 | Không có |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE | 1,00 | 0,70 | 0,83 | Không có |

- Bộ nhận diện khó nhất: SDT, vì có nhiều dạng biểu diễn như số liền, dấu cách, dấu chấm và tiền tố +84.
- Báo nhầm chấp nhận được: Không ghi nhận báo nhầm trên tập dev. Lượt trước bỏ sót 5 số quốc tế +84, sau khi bổ sung mẫu 2–3–4 đã nhận diện đủ.
- Nguồn regex: Tham khảo ChatGPT, bổ sung nhánh SDT quốc tế +84 dạng 2–3–4 và chạy lại trên dev để xác minh.

Kết quả riêng sáu loại bắt buộc:

- Precision: 1,00.
- Recall: 1,00.
- F1: 1,00.
- TP: 59.
- FP: 0.
- FN: 0.
- Khớp chính xác span: 59/59.

F1 của sáu loại bắt buộc tăng từ 0,34 lên 0,96 và đạt 1,00. Tổng CLI còn 25 FN thuộc HO_TEN và DIA_CHI, không thực hiện vì là phần nâng cao.

Chưa đánh giá F1 trên tập kiểm.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | token | Nhà khoa học dữ liệu | Nối bảng theo khách mà không cần số thật |
| CCCD | thay:<CCCD> | Nhà khoa học dữ liệu | Không cần số định danh gốc |
| STK | thay:<STK> | Nhà khoa học dữ liệu | Bảo vệ thông tin tài khoản |
| THE | thay:<THE> | Nhà khoa học dữ liệu | Bảo vệ thông tin thẻ |
| HO_TEN | Không triển khai | Nhà khoa học dữ liệu | Ngoài phạm vi nhận diện bắt buộc; vẫn có nguy cơ tồn tại trong bản xuất |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách: sử dụng token với cùng khóa và cách chuẩn hóa. Toán tử thay tạo cùng một nhãn chung nên không phân biệt được từng khách.
- Khóa CASECO_KHOA_TOKEN do bộ phận quản lý bảo mật được phân quyền giữ, không giao cho người nhận dữ liệu. Tổng đài viên chỉ được xem số thật khi cần gọi lại khách, có ticket hợp lệ và đang trong ca.
- Bản chat đã che không được đưa lên trợ lý AI công cộng vì vẫn có thể chứa dữ liệu cá nhân và token cho phép liên kết. Bản xuất được xử lý như dữ liệu Hạn chế.

Kết quả thực nghiệm:

- Xuất thành công `ket-qua/chat_kiem_da_che.csv` gồm 180 dòng.
- Kiểm tra 10 dòng đầu, có 12 đoạn được thay thế.
- Quét lại mẫu không phát hiện thêm dấu hiệu thuộc sáu loại bắt buộc.
- 47/47 số điện thoại chuẩn hóa tạo token nhất quán khi chuyển cách biểu diễn sang +84 với cùng khóa.
- Khóa ngẫu nhiên chỉ tồn tại trong tiến trình thực nghiệm. Khi nối hai nguồn thực tế cần sử dụng cùng khóa được quản lý.

Token hóa không đồng nghĩa với ẩn danh. Kết quả kiểm tra 10 dòng không bảo đảm toàn bộ bản xuất đã loại bỏ hết PII.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Cá nhân có đồng ý không | Nếu không, sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP | Đồng ý có điều kiện | Giữ nguyên; chỉ xem hồ sơ liên quan đến ticket |
| Y02 | TỪ CHỐI | Đồng ý | Không sửa |
| Y03 | TỪ CHỐI | Đồng ý ở cấu hình hiện tại | Chỉ xem xét cấp sau khi xác định dữ liệu tối thiểu cần cho mô hình |
| Y04 | CẤP | Đồng ý có điều kiện | Giữ nguyên; cần token tương thích giữa hai nguồn |
| Y05 | CẤP | Đồng ý về giới hạn quyền | Giữ nguyên; cần cơ chế gửi qua hệ thống được cấp quyền và kiểm tra đồng ý tiếp thị |
| Y06 | TỪ CHỐI | Đồng ý | Không sửa |
| Y07 | CẤP | Đồng ý có điều kiện | Giữ nguyên; giới hạn theo hồ sơ cần duyệt và ticket |
| Y08 | TỪ CHỐI | Đồng ý | Không sửa |
| Y09 | TỪ CHỐI | Đồng ý | Không sửa; bàn giao ticket cho người trong ca |
| Y10 | CẤP | Đồng ý | Không sửa |

Tổng kết:

- CẤP: 5 yêu cầu.
- TỪ CHỐI: 5 yêu cầu.
- CẤP MỘT PHẦN: 0 yêu cầu.

Áp dụng mặc định từ chối, đặc quyền tối thiểu, RBAC kết hợp ABAC theo ticket, ca làm việc và mục đích.

Một chỗ cần tách nhiệm vụ: Data Owner phê duyệt quyền truy cập dữ liệu Hạn chế, Data Engineering thực thi quyền đã duyệt. Người yêu cầu không được tự phê duyệt quyền cho mình.

Ma trận hiện kiểm soát theo vai trò và lớp dữ liệu. Việc xác thực ticket và giới hạn truy cập đúng hồ sơ cần được thực hiện riêng trong hệ thống thực tế.

## Chặng 4 · Lịch lưu giữ

Ngày mô phỏng: 03/12/2026.

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 22.495.000 |
| AN_DANH | 202.398.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

Số dòng còn hạn lưu giữ: 97.166.000.

Tổng số dòng được đánh giá: 324.048.000.

### Căn cứ pháp lý

Ba tập có sàn luật vận tải:

- chuyen_di: Nghị định 158/2024/NĐ-CP, Điều 18 khoản 2 điểm c, tối thiểu 36 tháng đối với dữ liệu hợp đồng điện tử.
- du_lieu_gsht: Thông tư 71/2024/TT-BCA, Điều 11 khoản 5, tối thiểu 12 tháng.
- hinh_anh_lai_xe: Thông tư 71/2024/TT-BCA, Điều 11 khoản 5, tối thiểu 3 tháng.

diem_gps_tho là GPS do ứng dụng tài xế gửi, không phải dữ liệu từ thiết bị GSHT nên không mặc nhiên áp dụng cùng thời hạn.

Chứng từ thanh toán dùng trực tiếp để ghi sổ phải lưu tối thiểu 120 tháng theo Điều 13 Nghị định 174/2016/NĐ-CP.

### Căn cứ cần Pháp chế xác nhận

Tập log_dang_nhap đang đề xuất lưu 12 tháng.

Câu hỏi cho Pháp chế: Quy định tại Điều 27 khoản 3 Nghị định 53/2022/NĐ-CP còn áp dụng cho nhật ký đăng nhập của CaseCo tại ngày đánh giá hay không? Nếu không, văn bản nào quy định thời hạn và mốc tính phù hợp?

Các thời hạn nội bộ chưa có sàn luật cần được xác nhận theo mục đích xử lý.

### Legal Hold

Ba lô dữ liệu năm 2022 đã hết hạn lưu giữ thông thường nhưng vẫn phải giữ pháp lý:

- chat_ho_tro: 600.000 dòng.
- ghi_am_tong_dai: 69.000 dòng.
- du_lieu_gsht: 1.320.000 dòng.

Tổng giữ pháp lý: 1.989.000 dòng.

Hold của anh_cccd_tai_xe năm 2020 đã hết hiệu lực ngày 30/06/2025. Lô 40.000 dòng được tính vào hành động XOA.

Dữ liệu đang giữ pháp lý không được xóa vì cần bảo toàn chứng cứ. Pháp chế hoặc người có thẩm quyền phải xác nhận gỡ hold trước khi thực hiện lịch xử lý thông thường.

### Phê duyệt và bằng chứng xóa

Data Owner ký phê duyệt sau khi kiểm tra thời hạn và xác nhận không còn Legal Hold. Data Engineering thực thi và lưu nhật ký gồm tập dữ liệu, số dòng, thời điểm, người phê duyệt và kết quả thực hiện.

Bằng chứng được lưu trong hệ thống nhật ký kiểm toán có kiểm soát truy cập.

**Kết luận:** Bài lab đã thực hiện phân loại 20 trường, xây dựng ma trận 16 tổ hợp, nhận diện sáu loại PII, che dữ liệu theo người nhận, kiểm thử 10 yêu cầu và mô phỏng lịch lưu giữ 10 tập. Kết quả cho thấy cần kết hợp phân loại, kiểm soát truy cập, bảo vệ dữ liệu và Legal Hold trong toàn bộ vòng đời. Không thực hiện xóa dữ liệu thật.
