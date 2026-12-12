# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: T3 có PSI 0.17 ở số năm kinh nghiệm, chỉ chạm ngưỡng cảnh báo 0.10; khớp vẫn 0.69 và DI 0.99, nguyên nhân là chiến dịch tuyển người mới (TD-02), nên nhóm chỉ điều tra (DIEU_TRA). T4 có PSI 1.29 ở điểm bài kiểm tra, vượt ngưỡng dừng 0.25, kéo theo tỷ lệ đề xuất duyệt 0.87, lệch duyệt 0.32 và khớp rơi còn 0.57: bộ đề B (TD-03) làm cùng điểm số mang nghĩa khác, nên nhóm tạm dừng (TAM_DUNG) và không huấn luyện lại khi chưa có nhãn.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: PSI T6 là 0.17, không tăng so với T5 (0.18), nhưng tỷ lệ duyệt rơi từ 0.53 xuống 0.41 và DI từ 0.83 xuống 0.62. Nhật ký quyết định ghi ngưỡng 0.58 trong khi sổ đăng ký ghi ngưỡng được duyệt 0.50 và nhật ký thay đổi không có dòng nào: 84 hồ sơ bị đề xuất khác đi (36 nữ, 48 nam). Không có sổ đăng ký thì không có mốc 0.50 để đối chiếu, nhóm dễ đổ cho trôi công bằng và huấn luyện lại trên một lỗi cấu hình.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: DI_GIOI_TINH (cảnh báo 0.85, dừng 0.80). Phần B cho thấy với khoảng 100 nữ mỗi tháng, KTC 95% của DI rộng cỡ 0.2 (T1 [0.75, 0.99]); T5 có DI 0.83 nhưng KTC [0.71, 0.96] vẫn chứa 0.80. Nhóm muốn giữ con số nhưng đổi cách áp: dừng khi KTC nằm hẳn dưới 0.80 (như T6 [0.50, 0.75]) và theo dõi DI theo cửa sổ 4 tháng (khoảng 362 nữ là đủ lực cho DI 0.80).

## Nguồn đã kiểm lại

- SEC, In the Matter of Knight Capital Americas LLC, File No. 3-15570 (16/10/2013), đoạn 19: 97 email “Power Peg disabled” trước 9:30, không được thiết kế làm cảnh báo hệ thống. https://www.sec.gov/litigation/admin/2013/34-70694.pdf
- NYDFS, Report on Apple Card Investigation (3/2021): dữ liệu của gần 400.000 người nộp đơn ở New York; phân tích không cho thấy vi phạm luật cho vay công bằng. https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf
- Federal Reserve, SR 11-7 (4/4/2011): ba thành phần thẩm định là đánh giá tính đúng đắn về khái niệm, giám sát liên tục, phân tích kết quả (gồm back-testing). https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm
- Mọi số khác lấy từ `ket-qua/` (theo-doi.md, canh-bao.md, so-mo-hinh.json, phan-b-*.md, phan-c-*.md) và đầu ra của `tai_hien.py --thang T6`.
