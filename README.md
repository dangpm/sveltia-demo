# sveltia-demo

Repo nội dung cho demo **Sveltia CMS** tại https://sveltia.dang.pm

- CMS đọc/ghi thẳng vào repo này qua GitHub API.
- Mỗi thao tác Save trong CMS = 1 commit ở đây.
- Cấu trúc:
  - `content/blog/` — bài viết (folder collection)
  - `content/pages/` — trang tĩnh (about)
  - `content/settings/` — cấu hình site (JSON)
  - `static/images/` — ảnh upload từ CMS

Admin + OAuth relay host trên VPS 5 krycloud (`/opt/kry-sveltia/`). Đây chỉ là kho nội dung.
