
# Checkpoint 1 · Data Governance Charter · Bài cá nhân

| Phần | Bằng chứng (đường dẫn) | Cá nhân tự đánh giá |
|---|---|---|
| Vai trò và RACI (Ngày 2) | [RACI Day 02](https://github.com/Thangvipsv4/K5-L3-Track5-Day02-OneTeam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) | Có 5 quyết định, mỗi quyết định có đúng một A |
| Glossary và catalog (Ngày 3) | Chưa có sản phẩm Day 03 | Chưa có bằng chứng catalog, glossary và baseline; cần bổ sung |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | [Charter Day 04](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/van-hanh/charter-v0.md) | Có 12 quy tắc, 12 cạnh lineage, SLA và hợp đồng chất lượng đề xuất |
| Phân loại trường (Ngày 5) | [phan-loai-truong.csv](../ngay-05/phan-loai-truong.csv) | Đủ 20 trường, có lớp, loại DLCN, căn cứ và owner |
| Ma trận truy cập (Ngày 5) | [ma-tran-truy-cap.csv](../ngay-05/ma-tran-truy-cap.csv) | Đủ 16 tổ hợp, kiểm thử 10 yêu cầu, 5 cấp và 5 từ chối |
| Lịch lưu giữ (Ngày 5) | [lich-luu-giu.csv](../ngay-05/lich-luu-giu.csv) | Đủ 10 tập dữ liệu, có thời hạn, hành động và xử lý Legal Hold |

## Soát chéo owner

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành là A cho quyết định đổi hệ số cước | Chưa có bằng chứng | Trưởng khối Vận hành | Trưởng khối Vận hành | Khớp Day 02, 04, 05; chưa xác minh Day 03 |
| trang_thai | Trưởng khối Vận hành là owner cấp bảng chuyến đi theo hồ sơ CaseCo | Chưa có bằng chứng | Trưởng khối Vận hành | Không có hàng trực tiếp trong danh mục 20 trường | Khớp phạm vi Day 02 và 04; chưa đủ bằng chứng Day 03 và 05 |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành là owner cấp bảng chuyến đi theo hồ sơ CaseCo | Chưa có bằng chứng | Trưởng khối Vận hành đối với khóa tài xế trong bảng chuyến đi | Đề xuất Trưởng khối Vận hành cho phần lớn hồ sơ tài xế; Giám đốc Tài chính là owner đề xuất cho tài khoản nhận thu nhập của tài xế | Chưa đủ bằng chứng để kết luận khớp toàn bộ; cần phân biệt khóa tham chiếu và hồ sơ tài xế |

Nguồn đối chiếu:

- [Hồ sơ CaseCo Day 02](https://github.com/Thangvipsv4/K5-L3-Track5-Day02-OneTeam-GovernanceCouncil/blob/main/docs/handouts/01-ho-so-caseco.md).
- [owners.md Day 04](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/skills/caseco-dq-rule/references/owners.md).
- [Phân loại Day 05](../ngay-05/phan-loai-truong.csv).

## Điểm yếu nhất cá nhân tự thấy

Điểm yếu nhất là chưa có sản phẩm Glossary và Catalog Day 03, dẫn đến thiếu baseline và chưa thể đối chiếu đầy đủ owner xuyên suốt bốn ngày.

Hướng khắc phục: bổ sung bằng chứng Day 03, xác nhận lại owner theo phạm vi từng tài sản, cập nhật Charter và bảng soát chéo.

Một số căn cứ pháp lý và thời hạn nội bộ Day 05 còn cần Pháp chế xác nhận.

## Kết quả Lab 5

- Nhận diện sáu loại PII bắt buộc trên dev đạt F1 = 1,00, khớp chính xác 59/59 span.
- Bản chat đã che gồm 180 dòng.
- Kiểm thử 10 yêu cầu truy cập: 5 cấp, 5 từ chối.
- Mô phỏng lưu giữ 324.048.000 dòng, trong đó 1.989.000 dòng được giữ pháp lý.
- Labkit Lab 5 đã đạt trạng thái Sẵn sàng nộp.

## Chấm chéo

Bài thực hiện theo hình thức cá nhân. Chưa có bằng chứng chấm chéo và đang chờ giảng viên xác nhận phương án thay thế.
