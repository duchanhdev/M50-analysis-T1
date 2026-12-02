# M50 — End-to-End Human-in-the-Loop Annotation Lab

Tài liệu phân tích đề tài **M50**, publish bằng **GitHub Pages**.

🔗 **Trang web:** https://duchanhdev.github.io/m50-analysis/

---

## Nội dung

| Mục | Nội dung |
|---|---|
| 01 | Vị trí trong danh sách đề tài |
| 02 | M50 là bài toán về cái gì |
| 03 | Nó giải quyết vấn đề gì |
| 04 | Ý tưởng cốt lỗi — **bước chọn hard cases** |
| 05 | Đầu ra cuối cùng |
| 06 | Kiểm tra & QC |
| 07 | Kịch bản demo |
| 08 | Tính ứng dụng |
| 09 | Rủi ro & bẫy cần tránh |
| 10 | Tham khảo: Day19 |

---

## Cấu trúc repo

```
.
├── index.html      ← toàn bộ nội dung (tự chứa, không phụ thuộc file ngoài)
├── README.md
└── .gitignore      ← chặn các file nguồn & file nội bộ của nhóm
```

Trang là **một file HTML độc lập** — không dùng framework, không CDN, không asset ngoài. Mở trực tiếp bằng trình duyệt là chạy được.

---

## Cập nhật phiên bản mới

Sửa `index.html` → commit → push. GitHub Pages tự rebuild trong vài phút.

```bash
# 1. Sửa index.html bằng editor

# 2. Xem thay đổi
git diff

# 3. Commit
git add index.html
git commit -m "Mô tả thay đổi"

# 4. Push
git push origin main
```

Sau khi push, chờ **1–5 phút** rồi tải lại trang (bấm `Ctrl+F5` để bỏ cache).

### Bump version hiển thị trên trang

Nếu muốn hiện số phiên bản, sửa dòng `<span class="chip">` trong `index.html` và commit như bình thường.

---

## Bật GitHub Pages (lần đầu)

1. Vào repo trên GitHub → tab **Settings**
2. **Pages** (mục *Code and automation*)
3. **Source**: chọn **Deploy from a branch**
4. **Branch**: `main` · **Folder**: `/ (root)`
5. **Save**

Sau ~1–2 phút, trang sẽ ở `https://<user>.github.io/<repo>/`.

> Link đúng đã ghi ở đầu file này — nếu bạn đổi tên repo thì sửa lại link cho khớp.

---

## Ghi chú

- Repo này chỉ publish **tài liệu phân tích**. Các file nguồn (đề tài gốc, tài liệu lớp, báo cáo nội bộ) đã được `.gitignore` loại trừ và **không** được commit.
- Nội dung phê bịch / rủi ro / gợi ý triển khai là **suy luận** từ mô tả đề tài, không trích dẫn trực tiếp từ tài liệu gốc.
