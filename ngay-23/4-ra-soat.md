# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Độ khớp 2 người chấm trên bộ đề 200 ca ≥ 90%; ≥ 10/15 nhóm thử nghiệm đã ký đồng ý ghi âm và chạy ≥ 1 cuộc họp thật; tỷ lệ sửa sơ bộ < 30% | Tiếp tục hoàn thiện bản giao ngày 60; nếu độ khớp < 90% thì chuẩn hóa lại tiêu chí chấm trước khi chạy tiếp; nếu < 8 nhóm tham gia thì rà lại quy trình xin đồng ý ghi âm | Trưởng nhóm sản phẩm và phụ trách kỹ thuật |
| Ngày 60 | Đã đạt ≥ 300/500 ca đầu việc thử nghiệm; tỷ lệ sửa trường chính < 20%; 0 ca tự chốt chưa duyệt; tỷ lệ mở nguồn ở mục cảnh báo ≥ 75%; hoàn tất hồ sơ phân loại rủi ro Điều 9 | Chuẩn bị mở cổng Mức 1 cho ngày 90; nếu tỷ lệ sửa > 25% hoặc mở nguồn < 60% thì báo trước lãnh đạo nguy cơ không qua cổng, tinh chỉnh prompt và giao diện cảnh báo | Trưởng nhóm sản phẩm |
| Ngày 90 | Đủ ≥ 500 ca đầu việc; tỷ lệ sửa < 15%; 0 ca tự chốt chưa duyệt; mở nguồn mục cảnh báo ≥ 80%; ≥ 70% thành viên xác nhận trong 24 giờ; < 50% nhóm quay lại NotebookLM | Đi tiếp (lên Mức 1, mở tầng Tiếp theo #5 và xem lại việc #7 Chờ); sửa cục bộ (kéo dài thử 30 ngày nếu sát ngưỡng 15–20%); hoặc dừng mở rộng và đổi hướng nếu chạm điều kiện dừng | Trưởng nhóm sản phẩm và đại diện lãnh đạo |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề chuẩn ≥ 200 ca và tập giữ kín: tỷ lệ đúng 4 trường ≥ 97% (Mức 2) hoặc sửa < 15% (Mức 1), chi phí mô hình mới chênh lệch bao nhiêu % và số việc bị mô hình mới làm thay | Chuyển đổi mô hình theo quy trình 5 bước (chạy bộ đề, tính lại bảng C, rà rủi ro bị nuốt, cập nhật lộ trình, thông báo người dùng và theo dõi khiếu nại 14 ngày); không đạt ngưỡng thì giữ mô hình hiện tại hoặc tìm nhà cung cấp dự phòng | Phụ trách kỹ thuật và trưởng nhóm sản phẩm |
| Giá mô hình thay đổi | Chi phí mô hình + hạ tầng mỗi cuộc họp thay đổi > 20%, hoặc biên lợi nhuận Mức 2 giảm xuống dưới 60% | Tính lại bảng C ở NV3: nếu biên Mức 2 < 60% thì tối ưu ngữ cảnh prompt, đổi sang mô hình nhỏ hơn đạt bộ đề hoặc điều chỉnh gói giá; nếu chi phí giảm ≥ 30% thì cân nhắc hạ giá gói hoặc mở rộng quy mô thử | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tính năng mới của Google Meet, Zoom, Teams hoặc NotebookLM đạt tỷ lệ bắt trùng phạm vi ≥ 80% và miễn phí trong gói có sẵn | Chấm lại cột Rủi ro bị nuốt ở NV2: nếu tăng lên ≥ 0,8 thì bỏ việc bị nuốt hoặc chuyển từ Tự làm sang Mua/tích hợp, tập trung nguồn lực vào quy trình xác nhận riêng của nhóm | Trưởng nhóm sản phẩm và đại diện lãnh đạo |
| Quy định mới hoặc hạn tuân thủ | Có hướng dẫn mới thuộc Luật Trí tuệ nhân tạo hoặc quy định bảo vệ dữ liệu cá nhân (ghi âm giọng nói) có hiệu lực trong vòng ≤ 90 ngày | Gắn mốc tuân thủ thành hạn cứng ở tầng Bây giờ, tạm dừng nâng mức tự động nếu chưa đủ bằng chứng tuân thủ, bổ sung cơ chế đồng ý và lưu vết kiểm toán | Đại diện tuân thủ và trưởng nhóm sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Nhóm dự án thử nghiệm thấy duyệt từng thẻ rườm rà hơn thói quen dùng NotebookLM nên bỏ dùng sau vài tuần (≥ 50% nhóm quay lại cách cũ hoặc xác nhận trong 24 giờ < 40%) | Điều kiện dừng | Bảng ba tầng (`3-lo-trinh-ba-tang.md`), dòng 8 (Điều kiện dừng), tầng Bây giờ |
| 2 | Thiếu bộ đề chuẩn từ cuộc họp thật 30–60 phút (nói chen ngang, lẫn tiếng Anh–Việt) khiến AI suy diễn sai hạn hoặc gán nhầm người nhận mà người dùng bấm duyệt máy móc không mở nguồn | Việc tầng Bây giờ | Bảng ba tầng (`3-lo-trinh-ba-tang.md`), dòng 1 và dòng 6, tầng Bây giờ (việc #1 xây bộ đề 200 ca và cài sẵn 5% ca sai chủ đích) |
| 3 | Các nền tảng họp lớn (Google Meet Gemini, Zoom AI Companion, Teams) hoặc NotebookLM ra mắt miễn phí tính năng chốt thẻ việc cá nhân và cảnh báo trùng phạm vi ngay trong phòng họp | Rủi ro theo dõi | Lịch rà soát (`4-ra-soat.md`), mục A dòng 6 (Đối thủ hoặc nền tảng lớn ra tính năng tương tự) và bảng ba tầng dòng 8 tầng Sau này |
