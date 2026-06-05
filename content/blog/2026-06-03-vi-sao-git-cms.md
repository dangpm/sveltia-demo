---
title: Vì sao chọn Git-based CMS?
date: 2026-06-03T14:30:00.000Z
thumbnail: ""
summary: Nội dung là file markdown trong Git — versioned, không cần database, không lo khoá nhà cung cấp.
author: Dang
tags:
  - kien-truc
  - git
---

Git-based CMS lưu nội dung dưới dạng **file markdown ngay trong repo**, thay vì trong một database riêng.

### Ưu điểm

- **Versioned sẵn:** mỗi thay đổi là một commit, xem lịch sử / rollback dễ dàng.
- **Không cần backend nặng:** CMS chạy hoàn toàn trên trình duyệt, chỉ cần một relay nhỏ để xác thực OAuth.
- **Không khoá nhà cung cấp:** nội dung là file của bạn, mang đi đâu cũng được.
- **Hợp với static site:** Astro, Hugo, Next, Eleventy… đều đọc thẳng các file này.

### Khi nào không hợp

Khi cần nhiều biên tập viên ghi đồng thời với realtime, hoặc nội dung cực lớn (hàng chục nghìn bài) — lúc đó database-backed CMS sẽ hợp hơn.
