# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 ở VAN_HANH, mã băm mô hình 2d8267ed (dữ liệu 804d5797, mã nguồn ce696694, cấu hình 77ef76ff), ngưỡng 0.50.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 trong sổ, NHOM_PT thử đưa thẳng PHAT_TRIEN -> VAN_HANH chỉ với EV-KD: cổng từ chối vì nhảy cóc giai đoạn, người phát triển tự duyệt mô hình của mình, thiếu EV-GS và EV-CN, và không có ghi chú căn cứ. Lần từ chối vẫn nằm trong lịch sử.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: CHU_HT duyệt sang KIEM_DINH với EV-DS, EV-CB, EV-MC (bước 3); UB_AI (Ủy ban Quản trị AI) duyệt KIEM_DINH -> VAN_HANH với EV-KD, EV-GS, EV-CN (bước 4), vì DriverFast là hệ thống cấp 3.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4, PSI_DAU_VAO 1.29 (điểm bài kiểm tra) vượt ngưỡng dừng 0.25; cùng tháng TY_LE_KHOP 0.57 dưới 0.60 và LECH_TY_LE_DUYET 0.32 trên 0.12.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03, Phòng Đào tạo đổi bộ đề kiểm tra sang đề B mà không báo chủ mô hình (bao_cho_chu_mo_hinh = KHONG). Điểm bài kiểm tra có PSI 1.29, tỷ lệ đề xuất duyệt nhảy lên 0.87: cùng một điểm nhưng không còn cùng nghĩa, nên xếp TROI_KHAI_NIEM. TD-04 ở T5 (quy đổi điểm đề B về thang A, RR_AI duyệt) đưa PSI điểm về 0.00.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: ứng viên nữ. Sau TD-05 (hợp tác Hội Nữ lái xe) số ứng viên nữ tăng từ 108 (T4) lên 283, phần nữ có từ 2 năm kinh nghiệm trở xuống là 0.77 so với 0.20 ở nam; tỷ lệ đề xuất duyệt nữ 0.47 so với nam 0.56, DI giới tính giảm còn 0.83 (cảnh báo).

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không. PSI lớn nhất T5 0.18 và T6 0.17 (đều là số năm kinh nghiệm), điểm bài kiểm tra 0.00 cả hai tháng; cơ cấu ứng viên nữ gần như không đổi (283 và 268, 0.77 và 0.79 ít kinh nghiệm), vậy mà DI giảm từ 0.83 xuống 0.62 và tỷ lệ duyệt từ 0.53 xuống 0.41.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: cả 800 quyết định của T6 dùng ngưỡng 0.58 thay cho ngưỡng 0.50 được duyệt; phiên bản 2.0 và mã băm 2d8267ed vẫn khớp sổ, điểm tính lại khớp nhật ký, và nhật ký thay đổi không có dòng nào về ngưỡng. Đây là THAY_DOI_KHONG_DUYET, không phải trôi.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 hồ sơ bị đề xuất từ chối mà với ngưỡng 0.50 sẽ được đề xuất duyệt (36 nữ, 48 nam); nhân viên vẫn duyệt 44 trong số đó. Tính theo tỷ lệ, nữ chịu nhiều hơn: 36/268 ≈ 13% ứng viên nữ so với 48/532 ≈ 9% ứng viên nam. Ví dụ Q04002: điểm 0.5534, bị đề xuất TU_CHOI với 0.58, lẽ ra DUYET với 0.50.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Đổi ngưỡng là thay đổi mô hình: lẽ ra CHU_HT đề xuất, RR_AI duyệt nếu là thay đổi nhỏ hoặc UB_AI nếu ảnh hưởng lớn (đổi tỷ lệ duyệt 14 điểm phần trăm và DI là thay đổi lớn của hệ thống cấp 3), ghi một dòng TD-.. trong nhật ký thay đổi và cập nhật ngưỡng trong sổ đăng ký (ket-qua/so-mo-hinh.json). Hành động: KHOI_PHUC ngưỡng 0.50, xét lại 84 hồ sơ, KT_NB soát vì sao pipeline đổi được ngưỡng mà không qua cổng.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG. Quyết định tuyển tài xế ảnh hưởng lớn tới sinh kế một người và là hệ thống cấp 3; mỗi hồ sơ phải có nhân viên tuyển dụng xem đề xuất kèm lý do và ra quyết định cuối.
- Ai được đảo một đề xuất của mô hình: VH, nhân viên tuyển dụng ra quyết định cuối, được đảo mọi đề xuất và ghi lý do đảo vào nhật ký quyết định; hồ sơ khiếu nại do CHU_HT xem lại.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: CHU_HT (Trưởng phòng Tuyển dụng tài xế) hoặc RR_AI tạm dừng hay khôi phục trong 1 ngày làm việc kể từ khi chạm ngưỡng dừng, báo UB_AI trong 2 ngày làm việc; UB_AI quyết định ngừng dùng hẳn trong 10 ngày làm việc.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 0.29, T4 0.43. Tháng 1 gần mức kiểm định (khớp 0.69, tức đảo khoảng 0.31): nhân viên vẫn tự xét, không đóng dấu cho máy. Tháng 4 tăng vọt vì mô hình đề xuất duyệt 0.87 sau khi đổi đề B; nhân viên nhận ra và đảo, nên tỷ lệ đảo là tín hiệu sớm của trôi khi nhãn thật chưa về.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại khi một chỉ số ở mức cảnh báo trở lên 3 tháng liên tiếp mà nguyên nhân đã rõ, không phải thay đổi không duyệt, và có ít nhất 6 tháng nhãn kết quả lái xe cho nhóm mới (ví dụ ứng viên nữ ít kinh nghiệm); phiên bản mới đăng ký lại từ G2 và chạy song song như challenger. Ngừng dùng khi DI dưới 0.80 hai tháng liên tiếp sau khi đã khôi phục, khi dữ liệu không còn được phép dùng, hoặc khi mục đích tuyển dụng thay đổi; UB_AI quyết định.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TIEP_TUC_CO_DIEU_KIEN
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) RR_AI khôi phục ngưỡng 0.50 và ghi dòng TD trong nhật ký thay đổi trong 1 ngày làm việc; CHU_HT cho xét lại 84 hồ sơ bị ảnh hưởng (40 hồ sơ nhân viên đã từ chối) trong 10 ngày làm việc. (2) CHU_HT cùng CHU_DL đưa điều khoản vào hợp đồng dữ liệu: Phòng Đào tạo, Marketing, Đối ngoại phải báo chủ mô hình trước mọi thay đổi bộ đề, chiến dịch, nguồn ứng viên, hạn 30 ngày; KT_NB soát quyền đổi ngưỡng trong pipeline trong 30 ngày. (3) RR_AI theo dõi DI hằng tuần cho nhóm ứng viên nữ mới vào nghề và trình UB_AI báo cáo rà soát EV-RS sau 3 tháng; nếu DI vẫn dưới 0.85 thì CHU_HT chuẩn bị phiên bản challenger đi lại từ G2.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET, giống T6: không có trôi dữ liệu nào, mà là một thay đổi triển khai không được soát (một máy chủ chạy code cũ, cờ cũ dùng lại), giống ngưỡng 0.58 được đổi mà không qua cổng.
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email “Power Peg disabled” gửi tới nhân viên trước 9:30 (lệnh SEC, đoạn 19). Không ai dừng vì các email này không được thiết kế làm cảnh báo hệ thống, nhân viên thường không đọc chúng, và không có quy trình nói ai được dừng khi chúng xuất hiện: cảnh báo thiếu người có quyền và hành động đã thống nhất.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): gần 400.000 người nộp đơn ở New York; KHONG_VI_PHAM: phân tích không cho thấy vi phạm luật cho vay công bằng. Một khiếu nại lan truyền là lý do điều tra, không phải bằng chứng thống kê.
- SR 11-7: ba thành phần của thẩm định mô hình: (1) đánh giá tính đúng đắn về khái niệm (conceptual soundness); (2) giám sát liên tục (ongoing monitoring), gồm kiểm tra quy trình và benchmarking; (3) phân tích kết quả (outcomes analysis), gồm back-testing.
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP, so đề xuất với quyết định cuối của nhân viên. Giới hạn: đó chỉ là nhãn thay thế; kết quả thật (tài xế có lái an toàn không) về sau nhiều tháng và chỉ có cho người được nhận, nên không biết người bị từ chối có lẽ ra lái tốt không, và nhân viên có thể cũng sai hoặc theo máy.
