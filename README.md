# M50 — End-to-End Human-in-the-Loop Annotation Lab

Tài liệu phân tích đề tài **M50**, publish bằng **GitHub Pages**.

🔗 **Trang web:** https://duchanhdev.github.io/M50-analysis-T1/

> **Lưu ý:** tên repo là `M50-analysis-T1` (viết hoa `M50`), nên URL có phân biệt hoa/thường.

---

## Nội dung

| Mục | Nội dung |
|---|---|
| 01 | Vị trí trong danh sách đề tài |
| 02 | Đề tài gốc (nguyên văn) |
| 03 | M50 là bài toán về cái gì |
| 04 | Nó giải quyết vấn đề gì |
| 05 | Ý tưởng cốt lỗi — bước chọn hard cases |
| 06 | Đầu ra cuối cùng |
| 07 | Kiểm tra & QC |
| 08 | Kịch bản demo |
| 09 | Tính ứng dụng |
| 10 | Rủi ro & bẫy cần tránh |
| 11 | Tham khảo: Day19 |

---

## Cấu trúc repo

```
.
├── index.html      ← toàn bộ nội dung (tự chứa, không phụ thuộc file ngoài)
├── README.md
├── .nojekyll       ← tắt Jekyll, Pages serve file thẳng (build nhanh & ổn định)
└── .gitignore      ← chặn các file nguồn & file nội bộ của nhóm
```

Trang là **một file HTML độc lập** — không dùng framework, không CDN, không asset ngoài. Mở trực tiếp bằng trình duyệt là chạy được.

---

## Bật GitHub Pages (lần đầu)

Trang hiện tại báo **404** vì GitHub Pages chưa được bật cho repo này. Làm theo các bước sau (1 lần duy nhất):

1. Mở repo: https://github.com/duchanhdev/M50-analysis-T1
2. Tab **Settings** → mục **Code and automation** → **Pages**
3. **Build and deployment** → **Source**: chọn **Deploy from a branch**
4. **Branch**: `main` · **Folder**: `/ (root)` → **Save**

Chờ **1–2 phút**, GitHub hiện thông báo *"Your site is live at ..."*. Sau đó truy cập:

🔗 https://duchanhdev.github.io/M50-analysis-T1/

> Nếu vẫn 404 sau 5 phút: kiểm tra repo **Settings → Pages** đã lưu đúng source chưa, và thử đổi tên repo thành chữ thường (`m50-analysis-t1`) — repo có ký tự hoa thì URL phải giữ nguyên chữ hoa.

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

Sửa chip trong header của `index.html`:

```html
<span class="chip">Phiên bản <b>v1.0</b></span>
```

Đổi `v1.0` → `v1.1` → `v2.0` … rồi commit như bình thường.

Dòng **"Cập nhật lần cuối"** ở footer **tự động** lấy từ commit gần nhất trên GitHub — không cần sửa tay. Nếu repo đổi tên, sửa URL trong thẻ `<script>` cuối file cho khớp.

---

## Ghi chú

- Repo này chỉ publish **tài liệu phân tích**. Các file nguồn (đề tài gốc, tài liệu lớp, báo cáo nội bộ) đã được `.gitignore` loại trừ và **không** được commit.
- Nội dung phê bịch / rủi ro / gợi ý triển khai là **suy luận** từ mô tả đề tài, không trích dẫn trực tiếp từ tài liệu gốc.
- Có `.nojekyll` nên Pages không chạy Jekyll → không bao giờ lỗi build do `README.md` hay file `.md` khác. Muốn deploy bằng Actions thì xem [Trang web chính thức của GitHub](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow).
