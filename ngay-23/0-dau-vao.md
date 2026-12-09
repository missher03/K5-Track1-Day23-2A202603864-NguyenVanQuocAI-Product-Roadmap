# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa có file CS9 riêng cho Sổ họp | Ước lượng chi phí mỗi cuộc họp 45 phút (mô hình, hạ tầng, công duyệt) và giá trị tránh làm lại 2 ngày công ở NV3 mục B; để mức tự tin thấp (0,5–0,8) ở NV2 và kiểm chứng thực tế ở tầng Bây giờ |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [Phiếu thiết kế Day 19](https://github.com/missher03/K5-Track1-Day19-muoi7/blob/main/three-option-design-sheet.md), [Tổng hợp 3 phiên thử](https://github.com/missher03/K5-Track1-Day19-muoi7/blob/main/group-feedback-synthesis.md), [Phỏng vấn Day 17](https://github.com/missher03/K5-Track1-Day17-muoi7): 3/3 người thử nhầm bản nháp AI là đã chốt, 0/3 chọn nhập tay A, 2/3 chọn C, 1/3 chọn B; làm lẫn phạm vi khiến nhóm mất thêm 2 ngày làm lại; phản chứng so sánh với NotebookLM | Nguồn trực tiếp viết 8 giả thuyết NV1 (luồng lai B+C, tách 3 trạng thái, cảnh báo trùng phạm vi), thiết kế ngưỡng mở nguồn ở cổng NV3 và căn cứ kinh tế NV4 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Mới có báo cáo chạy thử prototype 3 phiên ([group-feedback-synthesis.md](https://github.com/missher03/K5-Track1-Day19-muoi7/blob/main/group-feedback-synthesis.md)), chưa có bộ bằng chứng chạy họp thật 30–60 phút và danh sách rủi ro định lượng | Thêm việc chìm #2 ở NV1 (tầng Bây giờ): lập bộ bằng chứng chạy thử họp thật trên 15 nhóm dự án kèm danh sách rủi ro gán sai người nhận/hạn |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Chưa có bộ đề chuẩn gắn nhãn từ bản ghi cuộc họp thật | Thêm việc chìm #1 ở NV1 (tầng Bây giờ): xây bộ đề chuẩn 200 đầu việc từ 30 cuộc họp 30–60 phút có 2 người chấm độc lập; giữ Sẵn sàng đánh giá ≤ 0,3 ở NV2 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có hồ sơ phân loại rủi ro theo Luật AI và cơ chế xin đồng ý ghi âm cuộc họp | Thêm việc chìm #3 ở NV1 (tầng Bây giờ): gắn nhãn tương tác AI từ Mức 0 (Điều 11), xin đồng ý ghi âm/xóa bản ghi và hoàn tất phân loại rủi ro (Điều 9) trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có bảng theo dõi vận hành và ngưỡng quyết định 30/60/90 | Dùng khung lịch rà soát 30/60/90 và 4 sự kiện ở NV4 (`4-ra-soat.md`), không cần tạo việc riêng |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số đầu việc sau họp được thành viên xác nhận đúng phạm vi, đúng người phụ trách và đúng hạn trong vòng 24 giờ sau cuộc họp mà không phát sinh làm trùng hay sửa lại mỗi tuần (đầu việc/tuần)
- Chỉ số đầu vào 1: Tỷ lệ đầu việc AI trích xuất đúng đủ 4 trường (việc, phạm vi, người nhận, hạn) mà người nhận không phải sửa tay (%)
- Chỉ số đầu vào 2: Tỷ lệ ca trùng phạm vi hoặc chưa rõ người nhận được AI gắn cảnh báo đúng trước khi chốt (Recall cảnh báo mâu thuẫn, %)
- Chỉ số đầu vào 3: Tỷ lệ thành viên hoàn tất xác nhận thẻ việc cá nhân trong vòng 24 giờ sau khi kết thúc cuộc họp (%)
