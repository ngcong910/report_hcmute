# Template Báo cáo LaTeX HCMUTE (`report_hcmute`)

Mẫu báo cáo chuẩn định dạng **Trường Đại học Công nghệ Kỹ thuật TP. Hồ Chí Minh (HCM-UTE)** sử dụng **XeLaTeX**, font **Times New Roman 13pt**, giãn dòng **1.5**.

## Cấu trúc thư mục

```text
report_hcmute/
├── .gitignore
├── README.md
├── main.tex              # Tệp chính: cấu hình thông tin bìa & biên dịch báo cáo
├── hcmutereport.sty      # Style định dạng trang bìa đôi, lề, header/footer
├── references.bib        # Danh sách tài liệu tham khảo (chuẩn IEEEtran)
├── figures/
│   └── hcmute_logo.png   # Logo HCM-UTE (752x910 px)
└── chapters/
    ├── frontmatter.tex   # Lời cảm tạ & Tóm tắt
    ├── chapter1.tex      # Chương 1: Tổng quan
    ├── chapter2.tex      # Chương 2: Cơ sở lý thuyết
    ├── chapter3.tex      # Chương 3: Thiết kế và thực hiện
    └── chapter4.tex      # Chương 4: Kết quả và kết luận
```

## Hướng dẫn sử dụng nhanh (Overleaf / XeLaTeX)

1. **Tải lên Overleaf**: Upload hoặc Import repo này lên Overleaf.
2. **Chọn trình biên dịch**: Vào **Menu → Compiler → XeLaTeX** (bắt buộc để sử dụng `fontspec` và font `Times New Roman`).
3. **Cập nhật thông tin trang bìa**: Mở `main.tex` và chỉnh sửa khối `THÔNG TIN BÁO CÁO`:
   - `\cschool`, `\cfaculty`, `\cdepartment`: Tên trường, khoa, bộ môn.
   - `\creporttype`: Loại báo cáo (vd: `BÁO CÁO MÔN HỌC`, `ĐỒ ÁN MÔN HỌC`, `KHÓA LUẬN TỐT NGHIỆP`).
   - `\ctname`: Tên đề tài báo cáo.
   - `\cnganh`: Tên ngành học.
   - `\cstudents`: Dùng `\studentrow{Họ và tên}{MSSV}` cho từng sinh viên (có thể bỏ comment để thêm thành viên nhóm).
   - `\csSuperviseA`, `\cttime`: Tên giảng viên hướng dẫn và thời gian.
4. **Bìa phụ**: Mặc định bật cả `\coverpage` và `\subcoverpage`; comment `\subcoverpage` nếu chỉ cần 1 trang bìa.
5. **Viết nội dung**: Chỉnh sửa các tệp trong `chapters/`, đặt hình ảnh vào `figures/` và thêm tài liệu tham khảo vào `references.bib`.
