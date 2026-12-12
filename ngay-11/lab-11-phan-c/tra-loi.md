# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4 (chênh +0.214).
- Độ chính xác ước lượng và thật của tháng đó: ước lượng 0.780, thật 0.566.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Không có trôi khái niệm (quan hệ giữa điểm và nhãn giữ như lúc tham chiếu) và dữ liệu mới không rơi vào vùng chưa thấy. TD-03 đổi sang đề B dễ hơn: điểm bài kiểm tra cao lên nên mô hình tự tin hơn (ước lượng tăng lên 0.780) trong khi cùng điểm số không còn cùng năng lực, nên độ chính xác thật rơi còn 0.566.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không. Ước lượng T6 là 0.698, gần các tháng ổn định (thật 0.664, chênh +0.034); đổi ngưỡng chỉ dời ranh giới đề xuất, xác suất vẫn hiệu chỉnh tốt, nên CBPE không có tín hiệu gì. Thay đổi cấu hình phải bắt bằng vết kiểm toán hay chữ ký.

## 2 · Conformal

- q̂: 0.677 (giá trị thứ 721 của 800 điểm không phù hợp trên T1, α = 0.1).
- Tháng độ phủ thấp nhất và độ phủ: T4, độ phủ 0.741 (nữ 0.657, nam 0.754).
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ, 0.848 so với nam 0.911 (chung 0.902): bảo đảm 90% là trung bình chung, không cho từng nhóm; cần Mondrian conformal hiệu chuẩn riêng theo giới.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Bảo đảm chỉ đúng khi dữ liệu mới hoán đổi được với T1. Ở T4 đề B (TD-03) làm đổi cả phân phối điểm lẫn quan hệ điểm và nhãn, nên ngưỡng q̂ hiệu chuẩn trên T1 không còn đúng và độ phủ rơi xuống 0.741.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Số ca tập hai nhãn (chuyển người xét) và số ca tập rỗng, biết ngay lúc chấm. Ở T4 số ca hai nhãn giảm từ 379 (T1) xuống 257: mô hình “tự tin” bất thường, cùng chiều với CBPE báo sai.

## 3 · Ký số

- Tháng bị từ chối chạy: T6 (ngưỡng trong nhật ký 0.58 khác ngưỡng đã ký 0.50).
- Số quyết định bị lật: 84.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Chữ ký trên tuyên bố thành SAI (tuyên bố bị sửa sau khi ký), nên cấu hình bị từ chối: cả sáu tháng đều TỪ CHỐI chạy (T1–T5 lật 83, 83, 95, 85, 92 quyết định so với 0.58). Không thể hợp thức hóa ngưỡng mới bằng cách sửa file; muốn đổi phải qua cổng và ký lại. Nhóm đã khôi phục file gốc, chữ ký HỢP LỆ trở lại.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: HMAC dùng một khóa bí mật chung nên ai có khóa để kiểm cũng ký giả được; OMS/Sigstore dùng chữ ký bất đối xứng với chứng thư ngắn hạn Fulcio gắn danh tính người ký và ghi vào nhật ký minh bạch Rekor, nên biết ai đã ký và không xóa được dấu vết.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: (1) Ký số chặn ở cửa: hệ thống chỉ nạp mô hình và ngưỡng có chữ ký sau cổng G4, chặn kiểu T6 ngay từ ngày đầu; giới hạn: không biết gì về trôi dữ liệu hay khái niệm, và chỉ an toàn bằng việc quản lý khóa. (2) Conformal lúc ra quyết định: ca tập hai nhãn chuyển nhân viên xét, theo dõi số ca này hằng ngày như chỉ số không cần nhãn, hiệu chuẩn Mondrian theo giới; giới hạn: bảo đảm 90% mất khi dữ liệu không hoán đổi được, độ phủ chỉ đo được khi nhãn về. (3) CBPE ước lượng hiệu năng hằng tháng khi chờ nhãn, đặt cạnh PSI và tỷ lệ khớp; giới hạn: im lặng hoặc báo sai khi có trôi khái niệm (T4) và không thấy đổi ngưỡng. Khi CBPE và tỷ lệ khớp hay PSI nói ngược nhau thì coi là tín hiệu trôi khái niệm và điều tra nhật ký thay đổi.
