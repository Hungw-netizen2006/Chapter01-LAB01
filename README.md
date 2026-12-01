# Chapter01-LAB01
# FIT4112 - LAB 01: Khám phá và tiền xử lý dữ liệu với Pandas

## 1. Thống kê số lượng bản ghi trước và sau xử lý
- **Trước xử lý (`vgsales_lab_raw.csv`):** 1,212 bản ghi, 11 cột.
- **Sau xử lý (`vgsales_lab_cleaned.csv`):** 1,158 bản ghi, 11 cột (tỷ lệ giữ lại: **95.54%**).

## 2. Lý do xử lý dữ liệu
- **Loại bỏ bản ghi trùng hoàn toàn (12 dòng):** Tránh đếm lặp doanh số; chỉ xóa trùng toàn bộ các cột vì cùng một tựa game có thể phát hành trên nhiều nền tảng khác nhau.
- **Loại bỏ bản ghi thiếu `Year` (24 dòng) hoặc thiếu doanh số (6 ô):** Không điền giá trị thay thế (như Mean hay 0) để tránh làm sai lệch mốc thời gian phát hành và tổng doanh số thực tế.
- **Lọc giá trị không hợp lệ:** Loại bỏ năm ngoài phạm vi mô phỏng 2000–2020 (6 dòng), doanh số âm (6 dòng) và các bản ghi có tổng doanh số 4 khu vực lệch quá 0.02 so với `Global_Sales`.
- **Chuẩn hóa `Publisher` thiếu (18 dòng):** Gán nhãn `"Unknown"` để giữ lại các bản ghi có đầy đủ thông tin năm và doanh số hợp lệ.
- **Giữ nguyên giá trị ngoại lai (doanh số cao):** Các tựa game bán chạy đột biến phản ánh đặc thù thị trường game thay vì lỗi nhập liệu.

## 3. Nhận xét chất lượng dữ liệu
Sau tiền xử lý, bộ dữ liệu đạt độ nhất quán cao, không còn giá trị thiếu ở các trường định lượng, đảm bảo tính toàn vẹn để sử dụng trực tiếp cho bài thực hành trực quan hóa và phân tích ở LAB 02.
