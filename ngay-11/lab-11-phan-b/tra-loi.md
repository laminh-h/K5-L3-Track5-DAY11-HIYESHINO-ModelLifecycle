# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối đầu vào tháng t giống tập kiểm định; PSI lớn nhất chỉ do nhiễu lấy mẫu (n = 800) | Phân phối đầu vào tháng t khác tập kiểm định; PSI lớn nhất lớn hơn mức nhiễu | 0.01 | Một phía (PSI lớn hơn phân phối không) |
| Đặc trưng × tháng | Với mỗi ô (đặc trưng j, tháng t), phân phối của j ở tháng t giống tập kiểm định | Phân phối của j ở tháng t khác tập kiểm định | 0.05, hiệu chỉnh cho 24 ô (Bonferroni cho FWER, Benjamini–Hochberg cho FDR) | Một phía (đuôi phải của χ²) |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ đề xuất duyệt không đổi so với mức lúc kiểm định (0.55) trên chuỗi 4.800 quyết định | Có một điểm từ đó tỷ lệ duyệt tăng hoặc giảm | CUSUM k = 0.5, h = 5 (ARL0 khoảng 465 quan sát mỗi phía) | Hai phía |
| DI giới tính tháng t | DI giới tính tháng t ≥ 0.80 | DI giới tính tháng t < 0.80 | 0.05 (KTC 95% bootstrap phân tầng) | Một phía (DI thấp là xấu) |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019 (2000 mẫu bootstrap, n = 800; trung vị 0.007, phân vị 95 là 0.014).
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6 (PSI lớn nhất 0.174, 1.286, 0.182, 0.173, cùng p bootstrap 0.0005 < 0.01). T1 (p = 0.1059) và T2 (p = 0.3018) không bác bỏ.
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Lỏng. Khi không trôi, PSI lớn nhất hiếm khi vượt 0.019 (p99), lớn nhất trong 2000 mẫu chỉ 0.029, nên 0,10 cao gấp khoảng 5 lần p99: mọi tháng vượt 0,10 chắc chắn không phải nhiễu, nhưng một trôi thật có PSI 0.02–0.09 sẽ lọt. Quy tắc 0,10/0,25 là kinh nghiệm ngành, không gắn với cỡ mẫu hay tỷ lệ báo động sai; p-value chỉ nói “khó là nhiễu”, còn độ lớn (PSI 1.286 so với 0.17) mới nói mức nghiêm trọng.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp: cả bốn đặc trưng đều 0.017 / 0.014 / 0.017 / 0.012 ở hai cách. Bootstrap giữ cố định 977 hồ sơ gốc và chỉ rút lại tháng (N = 800), nên chỉ có nhiễu của một mẫu; 1/M + 1/N dành cho khi cả hai bên đều là mẫu và cho ngưỡng gần gấp đôi (0.030).
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không. p = 0.0005 là sàn của 2000 mẫu, chỉ nói cả hai đều không phải nhiễu. Độ lớn khác hẳn: T4 PSI 1.286 trên điểm bài kiểm tra (đổi đề B), T6 PSI 0.173 trên số năm kinh nghiệm, không tăng so với T5; vấn đề thật của T6 là ngưỡng 0.58 không duyệt, PSI không thấy được.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5 (trên 24 ô).
- Ô bị loại sau hiệu chỉnh: T5 · Loại xe (χ² = 7.0, p = 3.06e-02).
- Vì sao ô đó nhiều khả năng là báo động sai: p = 0.0306 lớn hơn ngưỡng Bonferroni 0.00208 và không qua BH; với 24 phép kiểm khi mọi H0 đúng, kỳ vọng 1.2 báo động sai (xác suất ít nhất một là 0.71). Độ lớn rất nhỏ (PSI loại xe 0.02), không có thay đổi nào trong nhật ký thay đổi về loại xe, và các tháng khác loại xe đều ổn định.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (báo động phía tăng ở Q02421).
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (báo động phía giảm ở Q04116).
- Báo động không nối được với thay đổi nào trong nhật ký: Lần 1, phía giảm, báo ở Q01503 tháng T2 (điểm bắt đầu Q01494). Nhật ký thay đổi không có dòng nào ở T2, ngưỡng vẫn 0.50 và PSI T2 là 0.01. Các lần khác nối được: T3 với TD-02, T4 với TD-03, T5 với TD-05, T6 với ngưỡng 0.58.
- Giải thích bằng ARL0: Với k = 0.5, h = 5, khi quá trình ổn định trung bình khoảng 465 quan sát có một báo động sai mỗi phía; chuỗi 4.800 quyết định nên kỳ vọng khoảng 10 báo động sai mỗi phía (tổng có 34 lần báo kể cả lặp). Một báo động ở T2 không đi kèm thay đổi nào là điều bình thường, không phải bằng chứng; chỉ báo động nối được với nhật ký thay đổi hay cột nguong mới là bằng chứng.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 [0.91, 1.00] (nằm hẳn trên 0.80) và T6 [0.50, 0.75] (nằm hẳn dưới 0.80). T5 DI 0.83 nhưng KTC [0.71, 0.96] chứa 0.80: chưa đủ bằng chứng, không phải “đạt”.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 (một phía, α = 0.05, lực 0.80, p_nam = 0.59), khoảng 4 tháng gộp với khoảng 100 nữ mỗi tháng; DI 0.85 cần 1217 (khoảng 13 tháng).
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo cáo DI mỗi tháng kèm số nữ và KTC 95%, không chỉ một con số; dùng thêm DI lũy kế cửa sổ trượt 4 tháng (khoảng 360 nữ, đủ lực cho DI 0.80) và CUSUM trên tỷ lệ duyệt nữ để phát hiện giảm nhỏ kéo dài. Chỉ dừng khi KTC nằm hẳn dưới 0.80 (như T6) hoặc DI dưới 0.80 hai cửa sổ liền; KTC chứa 0.80 thì điều tra và gộp thêm dữ liệu.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp 4.800 quyết định làm loãng cú sốc của một tháng (T4 có PSI 1.29) nên PSI gộp 0,08 che mất trôi; phải tính theo từng tháng. [3] 240 phép kiểm ở p < 0,05 không hiệu chỉnh thì kỳ vọng khoảng 2 báo động sai mỗi tháng, nên 2 đặc trưng ở tháng 2 đúng là mức nhiễu, không đáng huấn luyện lại. [5] DI tăng lên 0,99 ở T3 trùng chiến dịch tuyển người mới (TD-02) làm cơ cấu cả hai giới cùng đổi, không chứng minh “bản cập nhật nhỏ” cải thiện công bằng; và một bản cập nhật không có trong nhật ký thay đổi là thay đổi không duyệt. [6] Đặt ngưỡng sau khi xem dữ liệu để “vừa đúng một tháng vượt” là HARKing, ngưỡng không còn kiểm soát tỷ lệ báo động sai. [8] Đầu vào không trôi không có nghĩa hiệu năng giữ nguyên: T6 có ngưỡng bị đổi sang 0.58 và DI giảm còn 0.62 mà PSI không thấy; trôi khái niệm và thay đổi không kiểm soát không hiện trên PSI. [10] p = 0,03 của một phép trong nhiều phép không còn ý nghĩa sau hiệu chỉnh (Bonferroni loại ô T5 loại xe), và p nhỏ không nói độ lớn: PSI loại xe chỉ 0.02, không phải lý do dừng mô hình.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP 843, FP 6.128, FN 1.709, TN 29.775 (38.455 lượt; 2.552 dương tính; 6.971 cảnh báo).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: 0.33 / 0.12 / 0.83 / khoảng 8,3 cảnh báo cho một ca thật.
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Mốc khởi phát dựa vào lúc bác sĩ can thiệp (cấy máu, kháng sinh, mã ICD), nên đặc trưng như xét nghiệm đã được chỉ định mang sẵn dấu hiệu bác sĩ đã nghi ngờ; mô hình học lại phán đoán của bác sĩ (rò rỉ nhãn), nên AUC cao trên dữ liệu phát triển nhưng không bắt được ca bác sĩ chưa nghi.
- Một lý do AUC theo khung giờ bị lệch: Mỗi bệnh nhân góp nhiều khung giờ không độc lập, và phần lớn khung giờ của ca âm tính dài ngày rất dễ phân loại, nên AUC bị kéo lên bởi số lượng khung giờ chứ không phản ánh việc bắt đúng từng lượt nhập viện.
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM trên tỷ lệ cảnh báo (giống mục 3) và kiểm định hiệu hai tỷ lệ; tỷ lệ cảnh báo trên bệnh-nhân-ngày tăng vọt dù đầu vào bệnh nhân giảm, giống LECH_TY_LE_DUYET của DriverFast.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: 0.2055 − 0.0938 = 0.112, KTC 95% [0.100, 0.123]; không chứa 0.
- Tuần CUSUM báo động: Tuần +14 (mức nền 6 tuần đầu 0.0899, độ lệch chuẩn 0.0043; S tuần +7 là 4.73, tuần +14 là 18.5 > 5), khoảng một tháng trước khi Michigan tạm dừng cảnh báo vào tháng 4/2020.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Lớn hơn. Các ngày của cùng một bệnh nhân tương quan nên cỡ mẫu hiệu dụng nhỏ hơn số bệnh-nhân-ngày, KTC thật rộng hơn và p-value tính theo giả định độc lập là quá nhỏ.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Trước hết là trôi dữ liệu đầu vào (bệnh nhân COVID nặng hơn, sinh hiệu bất thường hơn), có thể kèm trôi khái niệm. Không có nhãn sepsis thì không kết luận được mô hình “hỏng” về độ chính xác; chỉ kết luận được tải cảnh báo đã đổi hẳn, đủ để điều tra và tạm dừng theo ngưỡng giám sát.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Sàng lọc. Nó so một tỷ số điểm với 0.80 mà không tính nhiễu; mục 4 cho thấy T5 có DI 0.83 nhưng KTC [0.71, 0.96], nên một con số DI đơn lẻ với khoảng 100 nữ chưa phải bằng chứng; §1607.4(D) cũ cũng nói chênh lệch nhỏ không ý nghĩa thống kê có thể không coi là tác động bất lợi.
- Rủi ro còn lại nếu bỏ báo cáo DI: Trách nhiệm disparate impact theo Title VII và án lệ vẫn còn; NYC Local Law 144 vẫn bắt kiểm toán thiên lệch và công bố impact ratio; EU AI Act xếp tuyển dụng vào Phụ lục III, phải giám sát sau khi đưa ra thị trường. Bỏ DI thì mất cả bằng chứng phòng vệ lẫn tín hiệu sớm như T6.
- Câu gửi Ủy ban: Ngưỡng DI của nhóm không dựa vào việc 0.80 có trong văn bản liên bang, mà dựa vào kiểm định đã đăng ký trước: báo cáo DI kèm số nữ và KTC 95%, cảnh báo khi DI dưới 0.85, dừng khi KTC nằm hẳn dưới 0.80, với cỡ mẫu đủ lực (khoảng 360 nữ).
