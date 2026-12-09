# Kho văn bản Đảng ủy xã Niêm Sơn (`ho-so-dang-uy/`)

> Đây là thư mục **chỉ đọc đối với AI** (trừ thư mục `05-du-thao-xuat/` dùng để lưu dự thảo và file Word xuất ra). Khi chuyên viên bổ sung văn bản của Đảng ủy xã Niêm Sơn vào đây, Agent `01-nghien-cuu-can-cu` và các Agent soạn thảo sẽ tự động tra cứu làm căn cứ gốc.

## Cấu trúc thư mục

| Thư mục | Chứa tài liệu gì | Lưu ý khi nạp |
|---|---|---|
| `01-quy-che-phan-cong/` | Quy chế làm việc BCH/BTV, QĐ phân công nhiệm vụ, Quy định phân cấp quản lý cán bộ, Quy chế 03 cơ quan tham mưu, văn bản ủy quyền ký `T/L`. | Ưu tiên bản chính thức đã ban hành (có số, ngày). Ghi rõ `(Hiệu lực)` nếu có nhiều bản sửa đổi. |
| `02-van-ban-dang-uy/` | Nghị quyết, Quyết định, Chỉ thị, Kết luận, Kế hoạch, Chương trình, Công văn... đã ban hành của Đảng ủy xã và 03 cơ quan tham mưu. | Đặt tên gợi nhớ: `So-KyHieu_Ngay_TrichYeu.docx` (hoặc `.pdf`, `.md`). |
| `03-van-ban-tinh-uy/` | Văn bản chỉ đạo, hướng dẫn của Tỉnh ủy Tuyên Quang, BTV Tỉnh ủy, Ban Tổ chức, Ban Tuyên giáo và Dân vận, UBKT, Văn phòng Tỉnh ủy. | Dùng để viện dẫn căn cứ cấp trên và kiểm tra mốc thời hạn báo cáo. |
| `04-so-lieu-bao-cao/` | Báo cáo định kỳ đã duyệt, bảng số liệu đảng viên, tổ chức đảng trực thuộc, danh bạ đầu mối đã xác nhận. | Ghi rõ ngày chốt số liệu. |
| `05-du-thao-xuat/` | **Thư mục đầu ra:** Dự thảo `.md`, tệp Word `.docx` và phụ lục bảng tính Excel `.xlsx` / `.csv` do bộ công cụ xuất ra theo quy ước `YYYY-MM-DD_LoaiVB_TrichYeu_v01.*`. | AI được phép ghi tại đây; không ghi đè tệp gốc ở mục 01–04. |

## Quy tắc an toàn bắt buộc khi bổ sung văn bản
- **KHÔNG** đưa tài liệu có đóng dấu **TUYỆT MẬT, TỐI MẬT, MẬT** hoặc hồ sơ kỷ luật/nhân sự mật vào môi trường AI không được cơ quan cho phép.
- Với danh sách đảng viên/cán bộ có số CCCD, địa chỉ, số điện thoại cá nhân: nên ẩn/mã hóa các cột nhạy cảm trước khi nạp nếu chỉ cần tổng hợp số liệu.
- Sau khi bổ sung Quy chế làm việc và Quyết định phân công vào `01-quy-che-phan-cong/`, cập nhật bảng lãnh đạo tại [`profile/co-quan-niem-son.md`](../profile/co-quan-niem-son.md).
