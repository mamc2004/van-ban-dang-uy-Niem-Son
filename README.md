# Bộ công cụ AI: Văn bản Đảng ủy xã Niêm Sơn (`Van-ban-Dang-uy-Niem-Son`)

> Bộ **Master Agent + 07 Agent chuyên trách + 09 Skill + 28 mẫu văn bản/biểu mẫu + 05 Script tự động (Word & Excel)** dành cho **chuyên viên các cơ quan chuyên trách tham mưu, giúp việc Đảng ủy cấp xã** (áp dụng trực tiếp cho **Đảng ủy xã Niêm Sơn, Đảng bộ tỉnh Tuyên Quang**).

## 1. Căn cứ xây dựng (hiệu lực hiện hành)

| Văn bản | Cơ quan ban hành | Phạm vi áp dụng trong bộ công cụ |
|---|---|---|
| **Quy định số 399-QĐ/TW**, ngày 09/01/2026 | Ban Bí thư | Thể loại (25 thể loại — Điều 5), thẩm quyền ban hành của Đảng ủy xã/phường/đặc khu (Điều 10) và cơ quan chuyên trách tham mưu, giúp việc (Điều 12), thể thức (Điều 14–17). *Thay Quy định 66-QĐ/TW.* |
| **Hướng dẫn số 05-HD/VPTW**, ngày 27/5/2026 | Văn phòng Trung ương Đảng | Thể thức và kỹ thuật trình bày văn bản giấy, văn bản điện tử của Đảng. *Thay Hướng dẫn 36-HD/VPTW.* |
| **Quy định số 298-QĐ/TW**, ngày 09/6/2025 | Ban Bí thư | Vị trí, chức năng, nhiệm vụ (15 nhóm nhiệm vụ), tổ chức bộ máy của Đảng ủy cấp trên trực tiếp của tổ chức cơ sở đảng ở xã, phường, đặc khu. |
| **Quy định số 299-QĐ/TW**, ngày 09/6/2025 | Ban Bí thư | Chức năng, nhiệm vụ, tổ chức bộ máy của 03 cơ quan chuyên trách tham mưu, giúp việc Đảng ủy xã, phường: **Văn phòng Đảng ủy**, **Ban Xây dựng Đảng**, **Cơ quan Ủy ban Kiểm tra Đảng ủy**. |
| **Văn bản riêng của Đảng ủy xã Niêm Sơn** | Đảng ủy xã Niêm Sơn | Bổ sung vào thư mục [`ho-so-dang-uy/`](./ho-so-dang-uy/README.md) và cập nhật [`profile/co-quan-niem-son.md`](./profile/co-quan-niem-son.md). |

> **Nguyên tắc tuyệt đối:** Không áp dụng Quy định 66-QĐ/TW, Hướng dẫn 36-HD/VPTW hay Nghị định 30/2020/NĐ-CP (văn bản chính quyền) cho thể thức văn bản Đảng.

---

## 2. Kiến trúc hệ thống

```text
Van-ban-Dang-uy-Niem-Son/
├── README.md                              # Tài liệu tổng quan & hướng dẫn sử dụng
├── CLAUDE.md                              # Quy tắc phiên làm việc (Claude Code / Desktop)
├── AGENTS.md                              # Quy tắc phiên làm việc (Antigravity / Codex / Cursor)
├── .claude-plugin/plugin.json             # Khai báo plugin chuẩn Claude Code
├── .agents/skills.json                    # Khai báo skill chuẩn Antigravity
├── profile/
│   └── co-quan-niem-son.md                # Hồ sơ cơ quan & danh bạ lãnh đạo (tách riêng dữ liệu)
├── ho-so-dang-uy/                         # KHO VĂN BẢN ĐẢNG ỦY XÃ NIÊM SƠN (bổ sung sau)
│   ├── README.md                          # Quy chuẩn nạp văn bản địa phương
│   ├── 01-quy-che-phan-cong/              # Quy chế làm việc, QĐ phân công nhiệm vụ, phân cấp
│   ├── 02-van-ban-dang-uy/                # Nghị quyết, QĐ, KH, CV... Đảng ủy đã ban hành
│   ├── 03-van-ban-tinh-uy/                # Văn bản chỉ đạo của Tỉnh ủy, các Ban Tỉnh ủy
│   ├── 04-so-lieu-bao-cao/                # Số liệu gốc, báo cáo định kỳ đã xác nhận
│   └── 05-du-thao-xuat/                   # Nơi lưu dự thảo (.md) và bản Word (.docx) xuất ra
├── agents/                                # 01 MASTER AGENT + 07 AGENT CHUYÊN TRÁCH
│   ├── 00-master-dieu-phoi.md             # [MASTER] Tổng điều phối & kiểm soát chất lượng
│   ├── 01-nghien-cuu-can-cu.md            # [THU THẬP - CHỈ ĐỌC] Tra cứu nguồn & đối chiếu căn cứ
│   ├── 02-chuyen-vien-van-phong-dang-uy.md# [THỰC THI] Chuyên viên Văn phòng Đảng ủy (QĐ 299)
│   ├── 03-chuyen-vien-ban-xay-dung-dang.md# [THỰC THI] Chuyên viên Ban Xây dựng Đảng (QĐ 299)
│   ├── 04-chuyen-vien-co-quan-ubkt.md     # [THỰC THI] Chuyên viên Cơ quan UBKT Đảng ủy (QĐ 299)
│   ├── 05-gac-cong-tham-quyen.md          # [GÁC CỔNG - CHỈ ĐỌC] Thẩm quyền 2 tầng (399 + 298 + 299)
│   ├── 06-gac-cong-the-thuc-hd05.md       # [GÁC CỔNG - CHỈ ĐỌC] Thể thức HD 05 & văn phong Đảng
│   └── 07-gac-cong-bao-mat-ban-giao.md    # [GÁC CỔNG - CHỈ ĐỌC] Bảo mật, chống bịa & kiểm định bàn giao
└── skills/                                # 09 SKILL CHUYÊN SÂU + MẪU + SCRIPT WORD/EXCEL
    ├── dieu-phoi-van-ban-dang-uy/         # Skill 1: Giao thức điều phối dây chuyền & hồ sơ chạy .run/
    ├── tham-quyen-va-chuc-nang-298-299-399/ # Skill 2: Ma trận Điều 10/12 QĐ 399 & chức năng QĐ 298/299
    ├── the-thuc-hd05-va-van-phong/        # Skill 3: Chuẩn thể thức HD 05 & văn phong ngôn ngữ Đảng
    ├── soan-thao-van-ban-cap-uy/          # Skill 4: Soạn thảo đủ 20 thể loại BCH/BTV + 17 mẫu chuẩn
    ├── nghiep-vu-van-phong-dang-uy/       # Skill 5: Nghiệp vụ & mẫu Văn phòng Đảng ủy (VPĐU)
    ├── nghiep-vu-ban-xay-dung-dang/       # Skill 6: Nghiệp vụ & mẫu Ban Xây dựng Đảng (BXDĐ)
    ├── nghiep-vu-co-quan-ubkt/            # Skill 7: Nghiệp vụ & mẫu UBKT & Cơ quan UBKT
    ├── tham-dinh-va-xuat-docx/            # Skill 8: Thẩm định 12 trục + Script kiểm tra, xuất DOCX & XLSX
    └── xuat-excel-va-bieu-mau/            # Skill 9: Lập, kiểm chứng công thức & xuất biểu mẫu Excel (.xlsx/.csv)
```

---

## 3. Phân vai 01 Master Agent và 07 Agent chuyên trách

| Vai trò | Agent | Quyền hạn | Chức năng chính |
|---|---|---|---|
| **Master Agent** | `00-master-dieu-phoi` | Điều phối toàn trình | Phân tuyến yêu cầu, chọn cơ quan chủ trì (VPĐU / BXDĐ / CQUBKT), vận hành vòng gác cổng `QUA/CHẶN`, chỉ bàn giao khi đạt đủ tiêu chí. |
| **Thu thập** | `01-nghien-cuu-can-cu` | Chỉ đọc | Quét `ho-so-dang-uy/` và quy định Trung ương, lập bảng căn cứ hợp lệ, số liệu có nguồn; không tự bịa. |
| **Thực thi (VPĐU)** | `02-chuyen-vien-van-phong-dang-uy` | Ghi dự thảo | Soạn văn bản điều hành của BCH/BTV và VPĐU: quy chế, chương trình công tác, thông báo kết luận Thường trực/BTV, biên bản, báo cáo tổng hợp, giấy mời, văn thư lưu trữ, chuyển đổi số. |
| **Thực thi (BXDĐ)** | `03-chuyen-vien-ban-xay-dung-dang` | Ghi dự thảo | Soạn văn bản 3 mảng tích hợp (Tổ chức - Cán bộ - Đảng viên - BVCB; Tuyên giáo; Dân vận) cho cả `.../BXDĐ` và tham mưu trình `.../ĐU`. |
| **Thực thi (UBKT)** | `04-chuyen-cu-co-quan-ubkt` (`04-chuyen-vien-co-quan-ubkt`) | Ghi dự thảo | Soạn văn bản kiểm tra, giám sát, thi hành kỷ luật, giải quyết khiếu nại/tố cáo, hiệp y nhân sự; tách rạch ròi `ĐU` / `UBKT` / `CQUBKT`. |
| **Gác cổng 1** | `05-gac-cong-tham-quyen` | Chỉ đọc (`QUA`/`CHẶN`) | Kiểm tra cổng thẩm quyền 2 tầng: đúng chủ thể & thể loại (Điều 10, Điều 12 QĐ 399), đúng chức năng (QĐ 298, QĐ 299), không quyết thay HĐND/UBND, không dùng `T/M THƯỜNG TRỰC`. |
| **Gác cổng 2** | `06-gac-cong-the-thuc-hd05` | Chỉ đọc (`QUA`/`CHẶN`) | Kiểm tra 15 tiêu chí thể thức HD 05, văn phong Đảng, dấu thanh tiếng Việt, viện dẫn; chạy `kiem-tra-van-ban.mjs`. |
| **Gác cổng 3** | `07-gac-cong-bao-mat-ban-giao` | Chỉ đọc (`QUA`/`CHẶN`) | Soát bí mật nhà nước, dữ liệu cá nhân cán bộ/đảng viên, khóa không tự điền số/ngày/chữ ký/dấu, tổng hợp danh mục `[CẦN XÁC MINH]` và xuất biên bản bàn giao. |

---

## 4. Hướng dẫn sử dụng nhanh

### 4.1. Dùng với Antigravity / Claude Code / Codex
1. Mở thư mục `Van-ban-Dang-uy-Niem-Son` làm workspace.
2. Khi bổ sung văn bản của Đảng ủy xã Niêm Sơn (Quy chế làm việc, Quyết định phân công, các văn bản đã ban hành...), chép tệp vào đúng thư mục con trong `ho-so-dang-uy/` và cập nhật thông tin nhân sự tại `profile/co-quan-niem-son.md`.
3. Giao việc bằng tiếng Việt tự nhiên, ví dụ:
   - *"Soạn dự thảo Kế hoạch của Ban Thường vụ Đảng ủy triển khai công tác tuyên truyền quý IV năm 2026 và xuất file Word."*
   - *"Soạn Thông báo kết luận của Thường trực Đảng ủy về tiến độ Đại hội chi bộ trực thuộc."*
   - *"Thẩm định dự thảo Công văn đa khối về rà soát vị trí việc làm trước khi trình Trưởng Ban Xây dựng Đảng ký."*
   - *"Soạn Quyết định thành lập Đoàn kiểm tra của Ủy ban Kiểm tra Đảng ủy về việc thực hiện quy chế làm việc tại Chi bộ X."*

### 4.2. Chạy bộ Script hỗ trợ (Node.js >= 18)
Cài đặt thư viện xuất Word một lần duy nhất trong `skills/tham-dinh-va-xuat-docx/scripts/`:
```powershell
cd skills/tham-dinh-va-xuat-docx/scripts
npm install
```
Sau đó sử dụng trực tiếp:
```powershell
# Xem danh mục đầy đủ 20 thể loại Điều 10, 17 thể loại Điều 12 và các chủ thể
node skills/tham-dinh-va-xuat-docx/scripts/tao-du-thao.mjs --list

# Tạo nhanh dự thảo .md và xuất ngay .docx chuẩn HD 05 (tự kiểm tra thẩm quyền)
node skills/tham-dinh-va-xuat-docx/scripts/tao-du-thao.mjs --loai KH --chu-the BTV --trich-yeu "triển khai công tác xây dựng Đảng năm 2027" --docx

# Kiểm tra cơ học tệp .md / .txt / .docx
node skills/tham-dinh-va-xuat-docx/scripts/kiem-tra-van-ban.mjs "ho-so-dang-uy/05-du-thao-xuat/du-thao.md"

# Xuất tệp .md bất kỳ ra .docx chuẩn HD 05
node skills/tham-dinh-va-xuat-docx/scripts/export-docx.mjs "ho-so-dang-uy/05-du-thao-xuat/du-thao.md"

# Xuất biểu mẫu Excel (.xlsx) có công thức động từ JSON, từ bảng trong .md, hoặc CSV (tự động hậu kiểm sau khi lưu)
node skills/tham-dinh-va-xuat-docx/scripts/export-excel.mjs --json skills/xuat-excel-va-bieu-mau/templates/mau-tong-hop-so-lieu-dang-vien.json
node skills/tham-dinh-va-xuat-docx/scripts/export-excel.mjs --md "ho-so-dang-uy/05-du-thao-xuat/du-thao.md"
node skills/tham-dinh-va-xuat-docx/scripts/export-excel.mjs --mau --format csv

# Tiền kiểm & hậu kiểm bảo toàn tính năng Excel (Pivot Table, Slicer, Power Query, Biểu đồ, VBA, chống ghi đè file gốc)
node skills/tham-dinh-va-xuat-docx/scripts/export-excel.mjs --inspect "file-nguon.xlsx"
node skills/tham-dinh-va-xuat-docx/scripts/export-excel.mjs --verify "file-dau-ra.xlsx" --source "file-nguon.xlsx"
python -I skills/tham-dinh-va-xuat-docx/scripts/kiem_tra_excel.py --inspect "file-nguon.xlsx"
python -I skills/tham-dinh-va-xuat-docx/scripts/kiem_tra_excel.py --verify "file-dau-ra.xlsx" --source "file-nguon.xlsx"
```

---

## 5. Cách bộ công cụ tự cải tiến
Mỗi khi lãnh đạo hoặc chuyên viên chỉnh sửa lặp lại một quy tắc thể thức, phân công thẩm quyền hoặc mẫu câu địa phương, ghi lại quy tắc đó vào `profile/co-quan-niem-son.md` (nếu là thông tin địa phương/nhiệm kỳ) hoặc cập nhật vào `references/` của skill tương ứng theo chu kỳ rà soát định kỳ, tuyệt đối không sao chép trùng quy tắc vào nhiều nơi gây lệch chuẩn.
