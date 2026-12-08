# Template Báo cáo Nghiên cứu / Đồ án Tốt nghiệp HCMUTE (`report_hcmute`)

Mẫu báo cáo chuẩn định dạng **Trường Đại học Công nghệ Kỹ thuật TP. Hồ Chí Minh (HCM-UTE)** sử dụng **XeLaTeX**, font **Times New Roman 13pt** (tiêu đề chương **14pt**), giãn dòng **1.5**.

## Cấu trúc thư mục

```text
report_hcmute/
├── .gitignore
├── README.md
├── main.tex                    # Tệp chính: cấu hình thông tin bìa & biên dịch báo cáo
├── hcmutereport.sty            # Style định dạng trang bìa đôi, lề, header/footer
├── references.bib              # Tài liệu tham khảo (phân nhóm: paper, book, online)
├── figures/
│   └── hcmute_logo.png         # Logo HCM-UTE (752x910 px)
└── chapters/
    ├── frontmatter.tex         # Tóm tắt, Lời cảm ơn, Bảng phân công & Tiến độ
    ├── abbreviations.tex       # Danh mục từ viết tắt
    ├── chapter1.tex            # Chương 1: Giới thiệu
    ├── chapter2.tex            # Chương 2: Cơ sở lý thuyết
    ├── chapter3.tex            # Chương 3: Thiết kế và thi công mô hình
    ├── chapter4.tex            # Chương 4: Thực nghiệm và đánh giá
    ├── chapter5.tex            # Chương 5: Kết luận và hướng phát triển
    └── appendix.tex            # Phụ lục A, B, C
```

## Hướng dẫn sử dụng nhanh

### 1. Biên dịch trên Overleaf
1. Upload hoặc Import repo này lên Overleaf.
2. Vào **Menu → Compiler → XeLaTeX** (bắt buộc cho `fontspec` và font `Times New Roman`).

### 2. Biên dịch cục bộ bằng MiKTeX / TeX Live
```powershell
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
```

### 3. Tùy chỉnh nội dung báo cáo mới
- **Thông tin trang bìa**: Chỉnh sửa khối `THÔNG TIN BÁO CÁO` ở phần đầu `main.tex` (`\creporttype`, `\ctname`, `\cnganh`, `\cstudents`, `\csSuperviseA`, `\cttime`). Có thể comment `\subcoverpage` nếu chỉ cần 1 trang bìa.
- **Nội dung các chương & phụ lục**: Chỉnh sửa các tệp trong `chapters/` và đặt hình ảnh vào `figures/`.
- **Tài liệu tham khảo phân nhóm**: Thêm mục vào `references.bib` kèm `keywords = {paper}`, `keywords = {book}`, hoặc `keywords = {online}` để tự động phân vào 3 nhóm trong mục `TÀI LIỆU THAM KHẢO`.
