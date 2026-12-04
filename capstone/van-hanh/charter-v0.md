
# Charter quản trị dữ liệu CaseCo · v0 · Bài cá nhân

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Kế thừa bảng RACI từ Day 02.

R: người thực hiện; A: người chịu trách nhiệm phê duyệt; C: người được tham vấn; I: người được thông báo.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | | C | C | R | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | A | C | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng/năm | A | C | | C | | I | | R |

Mỗi quyết định có đúng một người chịu trách nhiệm A.

Data Owner chịu trách nhiệm nghiệp vụ, Data Steward quản lý định nghĩa và chất lượng, Data Engineering thực hiện các biện pháp kỹ thuật với vai trò Custodian.

Nguồn: [RACI Day 02](https://github.com/Thangvipsv4/K5-L3-Track5-Day02-OneTeam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md).

## Glossary & catalog

Trạng thái: chưa có sản phẩm Day 03 để kế thừa. Các nội dung dưới đây là phương án đề xuất cho CaseCo, chưa phải kết quả thực nghiệm Day 03.

- Owner chương trình catalog: đề xuất Giám đốc Dữ liệu (CDO).
- Baseline độ phủ đủ owner, mô tả đã duyệt và phân loại dữ liệu cá nhân: chưa có số liệu đo Day 03.
- Mục tiêu đề xuất sau 90 ngày: ít nhất 90% trường trọng yếu có đủ ba thông tin; kiểm tra chất lượng mô tả trước khi duyệt.
- Mô tả do AI viết chỉ là bản nháp, phải đối chiếu nguồn và được người phụ trách nghiệp vụ duyệt.
- Data Steward đề xuất thuật ngữ, Data Owner phê duyệt; trạng thái gồm nháp, chờ duyệt và đã duyệt.
- Rà soát catalog và glossary hằng tháng hoặc khi thay đổi schema, định nghĩa nghiệp vụ.
- Không tính mô tả sao chép, owner không đúng hoặc phân loại chưa xác nhận vào độ phủ đạt yêu cầu.

Cần bổ sung sản phẩm và baseline thực tế của Day 03.

## Lineage và chất lượng dữ liệu

Kế thừa kết quả Day 04.

Với giá cước, trạng thái, mã tài xế, kênh, thời điểm ghi nhận và mã chuyến, Owner là Trưởng khối Vận hành, Steward là Steward dữ liệu chuyến đi, Custodian là Trưởng Data Engineering.

Với số tiền và đơn vị thanh toán, đề xuất Giám đốc Tài chính làm Owner, Chuyên viên đối soát thanh toán làm Steward và Trưởng Data Engineering làm Custodian.

- Owner chương trình chất lượng dữ liệu: đề xuất Giám đốc Dữ liệu (CDO).
- Có 12 quy tắc đề xuất: giá cước 3, trạng thái 2, mã tài xế 2, kênh 1, số tiền 1, đơn vị thanh toán 1, thời điểm ghi nhận 1 và mã chuyến 1.
- SLA khoanh vùng sự cố: mức 1 là 2 giờ, mức 2 là 8 giờ, mức 3 là 24 giờ.
- Cách ly dữ liệu sai nghiêm trọng trước khi đưa vào báo cáo hoặc mô hình. Cảnh báo các trường hợp cần xác minh. Chưa đề xuất chặn toàn bộ pipeline.
- Lineage có 12 cạnh. Thay đổi đơn vị giá cước có nguy cơ làm sai đặc trưng gia_tb_vnd.
- Hợp đồng chất lượng đề xuất gồm sáu cột, báo trước 7 ngày khi thay đổi kiểu hoặc đơn vị. Hợp đồng chưa được xác nhận chính thức.
- Ví dụ quy tắc 1-10-100: chi phí phòng ngừa 100.000 đồng, sửa sau khi nhập 1 triệu đồng, xử lý hậu quả 10 triệu đồng. Đây là số liệu minh họa.
- Kết quả do AI tạo từ caseco-dq-rule và caseco-dq-incident phải được kiểm tra nguồn, bằng chứng, ngưỡng, Owner và nguyên nhân gốc trước khi sử dụng.
- Rà soát quy tắc và ngưỡng hằng tháng hoặc khi thay đổi nguồn, schema và phát sinh sự cố.

Nguồn Day 04:

- [Charter Day 04](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/van-hanh/charter-v0.md).
- [Quy tắc CDE](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/chat-luong/quy-tac-cde.md).
- [SLA](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/chat-luong/sla.csv).
- [Lineage cột](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md).
- [Kết quả thực nghiệm Day 04](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/ngay-04/lab-4-skill-off.md#L24-L39). Số liệu từ các lượt chạy profile.py là kết quả quan sát, còn chờ đối soát nghiệp vụ.

## Phân loại, truy cập và vòng đời

Chính sách đề xuất dựa trên kết quả Lab 5.

### 1. Phân loại dữ liệu

CaseCo sử dụng bốn lớp:

| Lớp | Quy tắc xử lý tối thiểu |
|---|---|
| CONG_KHAI | Được chia sẻ và sử dụng với AI sau khi xác nhận đã duyệt công bố |
| NOI_BO | Lưu trong hệ thống nội bộ, truyền qua kết nối bảo mật, không tự ý chia sẻ ra ngoài |
| MAT | Mã hóa khi lưu và truyền, giới hạn quyền truy cập, che hoặc token hóa khi phân tích; không đưa bản gốc lên AI công cộng |
| HAN_CHE | Mã hóa, phê duyệt truy cập, ghi nhật ký, giới hạn người nhận và mục đích; không đưa lên AI công cộng |

Đã thực hiện phân loại 20 trường trong [phan-loai-truong.csv](../../ngay-05/phan-loai-truong.csv).

### 2. Phân loại pháp lý

Phân biệt dữ liệu cá nhân cơ bản, nhạy cảm và không phải dữ liệu cá nhân theo Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP.

Dữ liệu cá nhân nhạy cảm được ưu tiên xếp HAN_CHE. Dữ liệu cá nhân cơ bản vẫn có thể thuộc HAN_CHE nếu rủi ro cao.

Dữ liệu quan trọng và dữ liệu cốt lõi phải được đối chiếu với quy định và danh mục theo Luật Dữ liệu, không mặc nhiên đồng nhất với lớp HAN_CHE hoặc CDE.

### 3. Phê duyệt phân loại

Đề xuất Data Steward lập phân loại, Data Owner phê duyệt trong 5 ngày làm việc.

DPO được tham vấn khi trường chứa dữ liệu cá nhân hoặc có rủi ro quyền riêng tư.

### 4. Mô hình truy cập

Áp dụng RBAC kết hợp ABAC, đặc quyền tối thiểu và mặc định từ chối.

Ví dụ: tổng đài viên chỉ được xem số điện thoại thật để gọi lại khách khi có ticket hợp lệ và đang trong ca.

Xem [ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv).

Kết quả kiểm thử: 5 yêu cầu được cấp, 5 yêu cầu bị từ chối, không có yêu cầu cấp một phần.

### 5. Phê duyệt quyền Hạn chế

Đề xuất Data Owner phê duyệt quyền, tham vấn DPO khi có dữ liệu cá nhân nhạy cảm.

Data Engineering thực thi quyền đã duyệt. Người yêu cầu không được tự phê duyệt.

Rà soát quyền hằng quý và thu hồi khi nhân viên nghỉ việc hoặc thay đổi nhiệm vụ.

### 6. Kỹ thuật bảo vệ

- CONG_KHAI: sử dụng phiên bản đã được phê duyệt công bố.
- NOI_BO: xác thực người dùng và bảo mật đường truyền.
- MAT: mã hóa khi lưu, truyền; che hoặc token hóa khi hiển thị và phân tích.
- HAN_CHE: mã hóa, kiểm soát truy cập theo điều kiện, ghi nhật ký; chỉ cung cấp dạng dữ liệu tối thiểu cần thiết.

Số điện thoại được token hóa để nối bảng. Các PII bắt buộc còn lại được thay bằng nhãn.

Xem [chinh-sach-che.json](../../ngay-05/chinh-sach-che.json).

### 7. Quản lý khóa

Đề xuất Trưởng Data Engineering chịu trách nhiệm vận hành hệ thống quản lý khóa theo quyền được phê duyệt.

Khóa token và khóa mã hóa được lưu trong hệ thống quản lý bí mật, không lưu trong repository và không giao cho nhà khoa học dữ liệu nhận bản xuất.

Trong Lab 5, khóa token ngẫu nhiên chỉ tồn tại trong tiến trình thực nghiệm. Chưa triển khai hệ thống quản lý khóa thực tế.

### 8. Lưu giữ và Legal Hold

Áp dụng lịch cho 10 tập dữ liệu trong [lich-luu-giu.csv](../../ngay-05/lich-luu-giu.csv).

Data Owner ký phê duyệt xóa sau khi kiểm tra nghĩa vụ lưu giữ và Legal Hold. Data Engineering thực thi và lưu bằng chứng trong nhật ký kiểm toán.

Đề xuất Pháp chế hoặc người có thẩm quyền pháp lý phê duyệt việc đặt và gỡ Legal Hold.

Kết quả mô phỏng ngày 03/12/2026:

- GIỮ: 97.166.000 dòng.
- XOA: 22.495.000 dòng.
- AN_DANH: 202.398.000 dòng.
- LUU_TRU_LANH: 0 dòng.
- GIỮ PHÁP LÝ: 1.989.000 dòng.

Không thực hiện xóa dữ liệu thật.

### 9. Câu hỏi Pháp chế

Câu hỏi cần gửi: quy định tại Điều 27 khoản 3 Nghị định 53/2022/NĐ-CP còn áp dụng cho nhật ký đăng nhập của CaseCo tại ngày đánh giá hay không? Nếu không, văn bản nào quy định thời hạn và mốc tính phù hợp?

Trạng thái: đã chuẩn bị câu hỏi, chưa có bằng chứng đã gửi hoặc nhận phản hồi từ Pháp chế.

Xem toàn bộ kết quả tại [Lab 5](../../ngay-05/lab-5.md).

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
