# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

*Việc AI chính được thiết kế 4 mức: Trích xuất thẻ việc cá nhân, cảnh báo trùng phạm vi và chốt phân công sau họp (kết hợp việc #4 hạng 1 và việc #5 hạng 3 đều chọn Tự làm). Một đơn vị "việc" là 1 cuộc họp nhóm online tiêu chuẩn 45 phút (4 thành viên, trung bình 6 đầu việc).*

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Chuyển giọng nói thành văn bản và soạn bản nháp thẻ việc cá nhân (việc, phạm vi, người nhận, hạn) kèm trích dẫn mốc giây và nhãn `Bản nháp AI — Chưa chốt` | Đọc toàn bộ bản nháp, đối chiếu trích dẫn, sửa từng trường và bấm xác nhận hoặc từ chối 100% đầu việc; nhóm trưởng tự rà trùng phạm vi | Không cần: điểm xuất phát | Dữ liệu: 30 cuộc họp mẫu có đồng ý ghi âm; Hạ tầng: lưu nhật ký mọi bản nháp và thao tác sửa; Tuân thủ: hiển thị thông báo tương tác với AI ngay từ Mức 0 (Luật AI Điều 11) và xin đồng ý ghi âm; Con người: hướng dẫn nhóm phân biệt 3 trạng thái nháp, chờ và chốt | 100% | Thành viên nhận việc và nhóm trưởng |
| Mức 1 · Hỗ trợ có duyệt | Tự gắn sẵn trạng thái sẵn sàng cho các đầu việc rõ đủ 4 trường (cho xác nhận nhanh 1 chạm) và bật cờ vàng cảnh báo mọi mục thiếu người nhận, mơ hồ hạn hoặc nghi trùng phạm vi | Chỉ duyệt kỹ và mở trích dẫn nguồn cho các mục có cờ vàng/cảnh báo trùng (khoảng 30%) cùng kiểm tra mẫu ngẫu nhiên 10% mục đã rõ; giữ quyền sửa và hoàn tác | Tỷ lệ người nhận phải sửa trường chính < 15% trên ≥ 500 ca (đầu việc họp thật); 0 ca tự chốt gửi nhóm khi chưa bấm duyệt trên ≥ 500 ca (Quy tắc 3: lỗi thật < 0,6%); tỷ lệ người duyệt mở nguồn ở mục cảnh báo ≥ 80% (khắc phục lỗi 3/3 người thử Day 19 bỏ qua nguồn); trưởng nhóm sản phẩm xác nhận, ghi ngày và bản bộ đề 200 ca đã dùng | Dữ liệu: bộ đề chuẩn ≥ 200 ca có 2 người chấm khớp ≥ 90%; Hạ tầng: hàng chờ duyệt mục cờ vàng, ghi log hành vi mở nguồn và đường lùi về Mức 0; Tuân thủ: cơ chế xóa bản ghi theo yêu cầu và tách dữ liệu theo từng nhóm; Con người: cài sẵn 5% ca sai chủ đích vào hàng chờ để đo tỷ lệ người duyệt bắt được, chống thiên lệch tự động | 40% | Thành viên nhận việc duyệt mục cờ vàng; nhóm trưởng duyệt mục trùng phạm vi |
| Mức 2 · Tự động một phần | Tự động ghi nhận lên bảng việc chung của nhóm các đầu việc độ tin cậy cao (đủ 4 trường, không xung đột), tự đẩy vào hàng chờ `Chờ xác nhận` mọi mục mơ hồ hoặc trùng phạm vi | Xử lý khoảng 10% ca xung đột hoặc độ tin cậy thấp được AI chuyển lên và kiểm tra ngẫu nhiên 5% đầu việc AI tự cập nhật | Tỷ lệ trích xuất đúng đủ 4 trường ≥ 97% trên bộ đề chuẩn ≥ 500 ca (độ tin cậy 95% chắc tỷ lệ đúng > 95%); 0 ca gán nhầm người phụ trách hoặc bỏ sót xung đột phạm vi nghiêm trọng trên ≥ 1.000 ca chạy thử (Quy tắc 3: lỗi thật < 0,3%); tỷ lệ khiếu nại từ nhóm dùng thử < 1%; trưởng nhóm sản phẩm và phụ trách kỹ thuật cùng xác nhận | Dữ liệu: mở rộng bộ đề chuẩn lên ≥ 500 ca (gồm họp đông 6–8 người, nói lẫn Anh–Việt) và tập giữ kín; Hạ tầng: bảng giám sát độ trôi chất lượng, cảnh báo khi tỷ lệ sửa tăng > 10% và nút lùi tức thì về Mức 1; Tuân thủ: hoàn tất hồ sơ phân loại rủi ro (Luật AI Điều 9) và nhật ký kiểm toán ai chốt/sửa; Con người: phân công người trực xử lý khiếu nại và rà soát mẫu hằng tuần | 15% | Nhóm trưởng xử lý ca chuyển lên; vận hành kiểm tra ngẫu nhiên 5% |
| Mức 3 · Tự động có giám sát | Tự động chốt phân công trong dự án quen thuộc, đồng bộ vào bảng việc/lịch nhóm và tự gửi nhắc mốc phụ thuộc trước hạn; tự dừng chuyển người khi phát hiện mâu thuẫn mới | Theo dõi bảng số liệu chất lượng tổng hợp, xử lý các ngoại lệ bị gắn cờ và kiểm toán ngẫu nhiên 5% cuộc họp; giữ quyền hoàn tác toàn bộ phiên chốt | Đối chứng A/B trên ≥ 1.000 cuộc họp (Mức 3 so với Mức 2): tỷ lệ làm lại do lệch phạm vi giảm ≥ 50% và tỷ lệ khiếu nại < 0,5%; 0 lỗi phân công sai gây trễ mốc giao bài nghiêm trọng trên ≥ 3.000 ca (Quy tắc 3: lỗi thật < 0,1%); trưởng nhóm sản phẩm và đại diện tuân thủ cùng xác nhận | Dữ liệu: vòng lặp phản hồi từ ca người sửa để cập nhật tập kiểm thử theo quý; Hạ tầng: cơ chế ngắt tự động khi tỷ lệ hoàn tác > 2% trong 7 ngày để tự lùi về Mức 2; Tuân thủ: kiểm toán tuân thủ định kỳ 6 tháng và lưu vết toàn bộ thao tác đồng bộ ngoài; Con người: nhóm trưởng giữ quyền tắt tự động bất kỳ lúc nào và tập rà soát định kỳ để giữ kỹ năng | 5% | Nhóm trưởng xử lý ngoại lệ; QA nội bộ kiểm toán ngẫu nhiên 5% |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 1.800 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 700 đ
- Số phút mỗi lần duyệt: 8
- Chi phí một giờ của người duyệt: 60.000 đ
- Doanh thu hoặc giá trị mỗi việc: 12.000 đ
- Nguồn các số trên: Ước lượng của nhóm (chưa có file CS9) cho 1 cuộc họp online tiêu chuẩn 45 phút gồm 4 thành viên và ~6 đầu việc — mô hình gồm 45 phút chuyển giọng nói Whisper/STT (~1.100 đ) cộng 1 lượt LLM trích xuất và đối chiếu trùng phạm vi (~700 đ); hạ tầng lưu bản ghi tạm, nhật ký và hàng chờ (~700 đ); duyệt 100% tốn 8 phút quy đổi theo đơn giá công thành viên/vận hành 60.000 đ/giờ (giả định tính đủ chi phí thời gian duyệt để phản ánh đúng tổng giá trị kinh tế cho nhóm dùng); giá trị/doanh thu mục tiêu 12.000 đ/cuộc họp tương ứng gói nhóm 199.000 đ/tháng cho ~16 cuộc họp, thấp hơn rất nhiều so với thiệt hại làm lại 2 ngày công do lẫn phạm vi ghi nhận ở phỏng vấn Day 17 ([three-option-design-sheet.md](https://github.com/missher03/K5-Track1-Day19-muoi7/blob/main/three-option-design-sheet.md)).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 10.500 | 13% |
| Mức 1 | 40% | 5.700 | 53% |
| Mức 2 | 15% | 3.700 | 69% |
| Mức 3 | 5% | 2.900 | 76% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ đạt ngưỡng mục tiêu ≥ 60% từ Mức 2 (69%, chi phí 3.700 đ/cuộc họp) và tăng lên 76% ở Mức 3; ở Mức 0 biên chỉ 13% (gần như mất hết giá trị vào công duyệt tay) và Mức 1 mới đạt 53%. Vì vậy giai đoạn Mức 0–1 phải giữ ngắn và thử ở quy mô nhỏ (15 nhóm trong 3 tháng), còn Mức 2 là mức đích kinh tế bắt buộc phải đạt cổng trước khi mở rộng thương mại.
