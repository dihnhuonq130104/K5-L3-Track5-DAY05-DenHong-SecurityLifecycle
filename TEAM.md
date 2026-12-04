# TEAM · Track 5 · Day 05

- **Tên nhóm** DenHong
- **Lớp**
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi**

## Thành viên

Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @dihnhuonq130104 | Đinh Thị Hường | 2A202603569 | Nhóm trưởng. Lịch lưu giữ (`ngay-05/lich-luu-giu.csv`, Chặng 4 trong `lab-5.md`); giữ bảng owner chung và soát chéo owner; gom Charter (`capstone/van-hanh/charter-v0.md`) và `capstone/checkpoint-1.md`; chạy `python3 -m labkit` trước khi nộp |
| 2 | @Thuydesign | Nguyễn Thị Thanh Thúy | 2A202603523 | Phân loại 20 trường (`ngay-05/phan-loai-truong.csv`) và chính sách che (`ngay-05/chinh-sach-che.json`, Chặng 2 trong `lab-5.md`); viết các ý phân loại và kỹ thuật bảo vệ trong Charter |
| 3 | @laminh-h | Hoàng Lam Minh | 2A202603566 | Bộ nhận diện dữ liệu cá nhân (`ngay-05/nhan-dien.json`, Chặng 1 trong `lab-5.md`): sửa SDT, thêm CCCD, BIEN_SO, STK, THE; chạy `quet_pii.py` trên tập dev và tạo bản đã che tập kiểm |
| 4 | @nghongsan | Nguyễn Thị Hồng San | 2A202603513 | Ma trận truy cập (`ngay-05/ma-tran-truy-cap.csv`, Chặng 3 trong `lab-5.md`): 4 vai trò × 4 lớp, chạy 10 yêu cầu, chỉ ra chỗ tách nhiệm vụ; viết các ý mô hình truy cập và duyệt quyền trong Charter |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | @Thuydesign | @dihnhuonq130104, @nghongsan | @laminh-h |
| Chu trình 2 · truy cập | @nghongsan | @Thuydesign, @laminh-h | @dihnhuonq130104 |
| Chu trình 3 · bảo vệ và vòng đời | @dihnhuonq130104 | @laminh-h, @Thuydesign | @nghongsan |
| Lab 5 | @laminh-h | @nghongsan, @dihnhuonq130104 | @Thuydesign |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @dihnhuonq130104

- Việc đã làm: Lập lịch lưu giữ cho 10 tập dữ liệu: tìm sàn luật cho chuyến đi (NĐ 158/2024 Điều 18, 03 năm), GSHT và camera lái xe (TT 71/2024 Điều 11, 01 năm và 03 tháng), chứng từ kế toán (NĐ 174/2016 Điều 13, 10 năm); chạy `kiem_luu_giu.py` và kiểm ba lệnh giữ pháp lý năm 2022 không bị xóa. Gom Charter (chép RACI Ngày 2, glossary và lineage Ngày 4, viết chín ý Ngày 5) và điền soát chéo owner trong `checkpoint-1.md`.
- Điều học được: Lệnh giữ pháp lý đứng trên lịch lưu giữ: dữ liệu hết hạn mà đang là chứng cứ thì không được xóa, và chỉ người đặt lệnh mới được gỡ. Ngược lại, lệnh giữ đã hết hiệu lực (thanh tra thuế 2020) thì dữ liệu phải trở lại lịch bình thường, giữ thêm cũng là vi phạm.

### @Thuydesign

- Việc đã làm: Phân loại 20 trường vào bốn lớp, ghi căn cứ đến điểm, khoản của NĐ 356/2025 (ví dụ ảnh khuôn mặt dùng đối chiếu đăng nhập là sinh trắc học, điểm đ, chứ không chỉ là hình ảnh cá nhân ở Điều 3). Chọn toán tử che cho từng loại theo người nhận và tạo bản che tập kiểm.
- Điều học được: Token tất định nối được bảng nhưng cũng nối được các tập với nhau, nên dữ liệu token hóa vẫn là dữ liệu cá nhân đã giả danh; chỉ dùng token cho loại thật sự cần nối (SĐT), các loại khác thay bằng nhãn hoặc chỉ giữ 4 số cuối.

### @laminh-h

- Việc đã làm: Viết và sửa bộ nhận diện trong `nhan-dien.json`: SĐT ba dạng, CCCD kiểm mã tỉnh, biển số, STK cần ngữ cảnh, thẻ kiểm Luhn. Đọc từng dòng báo nhầm, bỏ sót trên tập dev, sửa lỗi regex chặn dấu chấm cuối câu làm sót 3 số căn cước; F1 tập dev từ 0,25 lên 1,00.
- Điều học được: Mẫu dễ nhầm (dãy 9 đến 14 số) nên để điểm thấp hơn ngưỡng và để ngữ cảnh kéo lên. Kiểm tra mã tỉnh không đủ để loại số khiếu nại vì chúng cũng bắt đầu bằng mã tỉnh hợp lệ, phải dùng từ loại trừ. Khi che trước lúc chia sẻ, bỏ sót đắt hơn báo nhầm.

### @nghongsan

- Việc đã làm: Viết ma trận truy cập 4 vai trò × 4 lớp theo mặc định từ chối, thêm điều kiện `co_ticket`, `trong_ca` và danh sách mục đích cho dữ liệu Hạn chế; chạy 10 yêu cầu (6 CẤP, 4 TỪ CHỐI) và giải thích từng quyết định; chỉ ra chỗ tách nhiệm vụ giữa người sửa STK tài xế và người duyệt chi thưởng.
- Điều học được: RBAC chỉ trả lời vai trò nào được thấy lớp nào; ABAC thêm điều kiện ngữ cảnh. Cùng là tổng đài viên, cùng một trường, nhưng có ticket và trong ca thì được thấy số thật, ngoài ca thì bị từ chối. Mục đích cũng phải được kiểm: gọi lại khách không cần số căn cước tài xế.
