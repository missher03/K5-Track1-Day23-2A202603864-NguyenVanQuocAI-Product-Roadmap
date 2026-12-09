# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Việc chìm (NV0 dòng 4): Xây bộ đề chuẩn 200 đầu việc từ 30 cuộc họp 30–60 phút có 2 người chấm độc lập cho đội sản phẩm | Có thước đo tin cậy để chấm đúng sai cho cả 4 trường phân công và mở cổng Mức 1 | Ta tin rằng xây bộ đề chuẩn 200 đầu việc họp thật có đáp án và tiêu chí chấm cho đội sản phẩm sẽ giúp đo chính xác tỷ lệ AI trích xuất đúng và phát hiện lỗi suy diễn hạn trước khi mở rộng | Độ khớp giữa 2 người chấm đạt ≥ 90% trên ≥ 200 ca đầu việc, hoàn tất trước ngày 30 |
| 2 | Việc chìm (NV0 dòng 3): Lập bộ bằng chứng chạy thử họp thật và danh sách rủi ro gán sai trên 15 nhóm dự án cho đội sản phẩm | Chứng minh được hiệu quả và ghi nhận đầy đủ các lỗi phát sinh ở cuộc họp thật 30–60 phút (ẩn số Day 19) | Ta tin rằng thu thập nhật ký chạy thử và lập danh sách rủi ro trên 15 nhóm họp thật cho đội sản phẩm sẽ cung cấp đủ bằng chứng định lượng để quyết định lên Mức 1 hoặc dừng ở ngày 90 | Thu thập đủ ≥ 500 ca đầu việc có nhật ký sửa/mở nguồn và 100% rủi ro phân loại mức độ nghiêm trọng, trước ngày 75 |
| 3 | Việc chìm (NV0 dòng 5): Gắn nhãn tương tác AI (Điều 11), cơ chế xin đồng ý ghi âm/xóa bản ghi và phân loại rủi ro Luật AI (Điều 9) cho nhóm dự án | Đảm bảo tuân thủ pháp lý và tạo sự yên tâm để thành viên cho phép ghi âm cuộc họp thật | Ta tin rằng hiển thị nhãn AI ngay từ Mức 0, xin đồng ý ghi âm đầu cuộc họp kèm nút xóa bản ghi cho nhóm dự án sẽ đạt tuân thủ đầy đủ và không làm cản trở việc tham gia chạy thử | 100% phiên họp hiển thị nhãn AI và lưu vết đồng ý ghi âm, hoàn tất hồ sơ phân loại rủi ro (Điều 9) trước ngày 60 |
| 4 | Tạo thẻ việc cá nhân nháp kèm trích dẫn mốc giây và tách tường minh 3 trạng thái (`Bản nháp AI` · `Chờ xác nhận` · `Đã chốt chung`) cho thành viên nhận việc sau họp | Xóa bỏ lỗi hiểu nhầm bản nháp AI là đã chốt (gặp ở 3/3 phiên thử Day 19) và giảm công nhập tay sau họp | Ta tin rằng tạo thẻ việc cá nhân có trích dẫn nguồn và tách rõ 3 trạng thái cho thành viên nhận việc sẽ giúp họ chốt đúng phạm vi, hạn trong 24 giờ thay vì tự ghi bảng thủ công | ≥ 70% thành viên hoàn tất xác nhận thẻ trong 24 giờ sau họp, 0 ca tự chốt khi chưa bấm duyệt và tỷ lệ sửa trường chính < 15%, trước ngày 90 |
| 5 | Luồng lai B+C: Tự động đối chiếu chéo phạm vi toàn nhóm để cảnh báo trùng việc/chưa rõ người nhận và cho xác nhận nhanh 1 chạm mục đã rõ cho nhóm dự án 3–8 người | Giảm công duyệt rườm rà khi họp dài và chặn lỗi làm trùng phạm vi gây trễ 2 ngày (phỏng vấn Day 17) | Ta tin rằng tự động đối chiếu chéo phạm vi để chỉ bắt duyệt kỹ mục có cảnh báo trùng hoặc thiếu người nhận cho nhóm dự án 3–8 người sẽ cắt tỷ lệ duyệt xuống ≤ 15% và tạo khác biệt rõ so với NotebookLM | Recall cảnh báo trùng phạm vi ≥ 85%, tỷ lệ đúng đủ 4 trường ≥ 97% trên ≥ 500 ca và tỷ lệ duyệt thực tế ≤ 15%, trước ngày 180 |
| 6 | Tóm tắt biên bản cuộc họp dài thành gạch đầu dòng theo chủ đề cho thành viên dự án | Giúp người vắng họp nắm nhanh nội dung thảo luận chính | Ta tin rằng cung cấp bản tóm tắt theo chủ đề cho thành viên dự án sẽ giúp giảm thời gian đọc lại bản ghi dài của cuộc họp | Thời gian đọc lại nội dung họp giảm ≥ 50% so với đọc toàn bộ bản ghi, kiểm chứng trước ngày 90 (nếu tích hợp sẵn) |
| 7 | Tự động đồng bộ thẻ việc đã chốt sang Google Calendar, Notion, Trello và gửi nhắc mốc phụ thuộc cho nhóm dự án | Giữ thói quen sử dụng lặp lại hằng tuần ngay trong công cụ quen thuộc của nhóm | Ta tin rằng đồng bộ thẻ đã chốt vào lịch và bảng việc sẵn có cho nhóm dự án sẽ tăng tỷ lệ nhóm duy trì dùng sản phẩm sau thử nghiệm | Tỷ lệ nhóm hoạt động lặp lại hằng tuần đạt ≥ 60% và tỷ lệ trễ mốc phụ thuộc giảm ≥ 30%, trước ngày 270 |
| 8 | Tự động chấm điểm mức độ đóng góp và thái độ tham gia của từng thành viên trong cuộc họp cho nhóm trưởng | Giúp nhóm trưởng có số liệu đánh giá năng suất cá nhân sau họp | Ta tin rằng chấm điểm đóng góp từng người từ bản ghi họp cho nhóm trưởng sẽ giúp phân bổ điểm nhóm công bằng hơn | Sai lệch so với đánh giá ngang hàng của nhóm < 15% và không làm giảm lượt phát biểu trong họp (< 10%), kiểm chứng nếu triển khai trước ngày 360 |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 2 | 0,6 | 0,3 | 0,1 | 5,51 | 2 | Tự làm | Việc chìm bắt buộc vì NV0 dòng 4 là Chưa; bộ đề 200 ca họp thật có rủi ro bị nuốt rất thấp (0,1) và là điều kiện mở cổng Mức 1 ở tầng Bây giờ |
| 2 | 4 | 4 | 0,8 | 3 | 0,4 | 0,3 | 0,1 | 2,74 | 5 | Tự làm | Đổi thứ hạng đẩy lên tầng Bây giờ trước việc #5 vì NV0 dòng 3 là Chưa; phải có bộ bằng chứng chạy thử ≥ 500 ca và danh sách rủi ro mới chứng minh được cổng Mức 1 |
| 3 | 5 | 3 | 0,8 | 2 | 0,5 | 0,3 | 0,1 | 3,99 | 4 | Tự làm | Đổi thứ hạng đẩy lên tầng Bây giờ trước việc #5 do hạn cứng tuân thủ Luật AI (báo AI Điều 11 ngay Mức 0, phân loại rủi ro Điều 9 xong trước Mức 2) |
| 4 | 5 | 5 | 0,8 | 2 | 0,6 | 0,3 | 0,3 | 6,16 | 1 | Tự làm | Hạng 1, giải quyết trực tiếp lỗi 3/3 người thử Day 19 hiểu nhầm bản nháp AI là đã chốt; công sức thấp (2) nhờ kế thừa prototype Sổ họp, triển khai ở tầng Bây giờ |
| 5 | 5 | 5 | 0,8 | 3 | 0,5 | 0,2 | 0,2 | 4,05 | 3 | Tự làm | Lợi thế khác biệt lõi chống bị NotebookLM nuốt (rủi ro bị nuốt 0,2), nhưng xếp ở tầng Tiếp theo sau #1, #2, #3 vì cần xong bộ đề, tuân thủ và dữ liệu Mức 1 trước khi tự động đối chiếu chéo |
| 6 | 5 | 3 | 0,8 | 2 | 0,6 | 0,3 | 0,9 | 2,39 | 6 | Mua | Rủi ro bị nuốt rất cao (0,9) do NotebookLM, Google Meet Gemini và Zoom AI Companion đã làm sẵn tốt; dùng API chuyển giọng nói và tóm tắt có sẵn thay vì tự xây |
| 7 | 4 | 3 | 0,5 | 3 | 0,3 | 0,2 | 0,4 | 1,00 | 7 | Chờ | Tự tin thấp (0,5) do chưa đo mức sẵn sàng trả tiền cho tích hợp và định dạng thẻ chưa chốt ở Mức 1; xem lại vào ngày 90 sau khi Mức 1 qua cổng |
| 8 | 2 | 2 | 0,5 | 4 | 0,2 | 0,1 | 0,6 | 0,20 | 8 | Không làm | Điểm thấp nhất (0,20), công sức cao (4), rủi ro đạo đức và tuân thủ cao khi dùng AI chấm điểm con người, dễ gây tâm lý ngại phát biểu trong họp và không giải quyết bài toán tránh trùng việc |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc #4 (thẻ việc cá nhân nháp kèm trích dẫn và 3 trạng thái) đạt 6,16 điểm cao nhất nhờ Độ phủ tối đa (5), Tác động tối đa (5) đánh trúng lỗi 3/3 người thử Day 19 nhầm bản nháp là đã chốt, Công sức thấp (2) do đã có khung prototype Sổ họp, Tự tin 0,8 từ bằng chứng thử nghiệm và Rủi ro bị nuốt thấp (0,3) vì gắn vào quy trình xác nhận riêng của nhóm.
