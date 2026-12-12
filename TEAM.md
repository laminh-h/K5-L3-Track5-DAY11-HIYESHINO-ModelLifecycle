# TEAM · Track 5 · Day 11

- **Tên nhóm** HIYESHINO
- **Lớp** E305
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | laminh-h | | | **A · Sổ đăng ký và giám sát.** Lab bước 1–3: huấn luyện v2, đăng ký vào sổ, đưa qua các cổng (giữ lần bị từ chối), chạy `theo_doi.py`, `ap_nguong.py`; điền `nguong.csv` dòng 4, `nhat-ky-giam-sat.csv`, `bao-cao-vong-doi.md` mục 1–2. Người duy nhất chạy script ghi vào `ket-qua/`. |
| 2 | nghongsan | | | **B · Điều tra và đề xuất.** Lab bước 4–6: điều tra tháng 6 (`tai_hien.py`), giám sát của con người, đề xuất cho Ủy ban; điền `bao-cao-vong-doi.md` mục 3–5 và `lab-11.md`. |
| 3 | dihnhuonq130104 | | | **C · Ca thật và Capstone.** Đọc `ca-that.md`, viết `bao-cao-vong-doi.md` mục 6; làm `capstone/khung-ai/ma-tran-kiem-soat.csv` (8 kiểm soát) và mục “Vòng đời mô hình” trong `capstone/van-hanh/charter-v0.md` (phối hợp A về ngưỡng). |
| 4 | Thuydesign | | | **D · Phần B nửa đầu.** `lab-11-phan-b/tra-loi.md` mục 0 (đăng ký trước, commit trước khi chạy `kiem_dinh.py`), mục 1 (PSI dưới H0), mục 2 (đa kiểm định). |
| 5 | Hung-341 | | | **E · Phần B nửa sau và điểm thưởng.** `lab-11-phan-b/tra-loi.md` mục 3 (CUSUM), mục 4 (lực kiểm định), mục 5 (monitoring theatre); nếu còn thời gian làm Phần C (`lab-11-phan-c/tra-loi.md`). |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

Nhóm có 5 người nên thêm hai vai: **Người soát** (chạy `kiem_*.py`, đối chiếu RUBRIC, kiểm ba lỗi bị trừ) và **Người chuẩn bị** (đọc trước tài liệu của chu trình kế tiếp). Số trong bảng là STT ở bảng Thành viên.

| Phần | Người gõ | Người đọc | Người chạy | Người soát | Người chuẩn bị |
|---|---|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | 1 | 2 | 3 | 4 | 5 |
| Chu trình 2 · Tái hiện quyết định | 2 | 3 | 4 | 5 | 1 |
| Chu trình 3 · Ngưỡng | 3 | 4 | 5 | 1 | 2 |
| Lab 11 | 4 | 5 | 1 | 2 | 3 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @laminh-h

- Việc đã làm: Huấn luyện v2, đăng ký DriverFast 2.0 vào sổ (thử để NHOM_PT tự đưa vào vận hành và bị cổng từ chối, rồi CHU_HT duyệt sang KIEM_DINH, UB_AI duyệt sang VAN_HANH, mã băm 2d8267ed); chạy theo_doi.py, đặt ngưỡng LECH_TY_LE_DUYET 0.08/0.12, áp ngưỡng và điền nhật ký giám sát sáu tháng, báo cáo mục 1–2.
- Điều học được: Cùng là PSI cao nhưng hai tháng phải xử lý khác nhau: T3 PSI 0.17 do chiến dịch tuyển người mới (TD-02) chỉ cần điều tra, còn T4 PSI 1.29 do đổi bộ đề (TD-03) phải tạm dừng; ngưỡng chỉ có tác dụng khi đi kèm người có quyền và hành động đã thống nhất.

### @nghongsan

- Việc đã làm: Điều tra tháng 6 bằng tai_hien.py: tìm ra cả 800 quyết định dùng ngưỡng 0.58 thay 0.50 được duyệt, 84 hồ sơ bị đề xuất khác đi (36 nữ, 48 nam); viết báo cáo mục 3–5 (giám sát của con người, tỷ lệ đảo T1 0.29 và T4 0.43, đề xuất TIEP_TUC_CO_DIEU_KIEN) và ba câu trong lab-11.md.
- Điều học được: Không phải mọi thay đổi đều là trôi: PSI T6 0.17 không tăng so với T5 mà DI rơi từ 0.83 xuống 0.62; chỉ vết kiểm toán (sổ đăng ký so với nhật ký quyết định) mới giải thích được, và huấn luyện lại khi chưa biết nguyên nhân sẽ sửa sai chỗ.

### @dihnhuonq130104

- Việc đã làm: Viết mục 6 đối chiếu ca thật, lấy số từ văn bản gốc (lệnh SEC về Knight Capital: 97 email trước giờ mở cửa; báo cáo NYDFS về Apple Card: gần 400.000 hồ sơ, không vi phạm; ba thành phần thẩm định của SR 11-7); làm ma trận tám kiểm soát vòng đời, chép Charter từ fork Ngày 10 và viết mục “Vòng đời mô hình”.
- Điều học được: Knight Capital có cảnh báo nhưng không ai coi đó là lệnh dừng, nên kiểm soát nào cũng phải có một chủ là chức danh nghiệp vụ hoặc tuyến 2 và một thời hạn bằng số; một người không thể làm chủ mọi kiểm soát.

### @Thuydesign

- Việc đã làm: Phần B: đăng ký trước H0, H1, α cho bốn câu trước khi chạy kiem_dinh.py; mục 1 PSI dưới H0 (phân vị 99 là 0.019, bác bỏ T3–T6); mục 2 đa kiểm định (6 / 5 / 5 báo động, ô T5 · Loại xe bị loại sau hiệu chỉnh).
- Điều học được: Ở n = 800, ngưỡng PSI 0.10 lỏng gấp khoảng năm lần phân vị 99 của nhiễu; p-value nhỏ chỉ nói “khó là nhiễu” chứ không nói mức nghiêm trọng, và kiểm 24 ô thì kỳ vọng 1.2 báo động sai nên phải hiệu chỉnh.

### @Hung-341

- Việc đã làm: Phần B mục 3–5: CUSUM ước lượng điểm bắt đầu T4 ở Q02406 và T6 ở Q04107, báo động T2 (Q01503) không nối được thay đổi nào; lực kiểm định DI (T4, T6 có KTC không chứa 0.80, cần 362 nữ); bắt sáu đoạn monitoring theatre; Phần C (CBPE, conformal, ký số cấu hình).
- Điều học được: KTC của DI chứa 0.80 nghĩa là chưa đủ bằng chứng chứ không phải “đạt” (T5 DI 0.83, KTC [0.71, 0.96]); và ký số cấu hình chặn được ngưỡng 0.58 ngay từ ngày đầu, trong khi CBPE và PSI đều không thấy.
