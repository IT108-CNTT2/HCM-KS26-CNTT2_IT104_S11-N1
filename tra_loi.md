# Trả lời bài N1

## 1. Bề rộng phần tử `html` của `lich-chup.html` ở 390 px

| | Bề rộng `html` |
|---|---|
| Trước khi sửa (chưa có thẻ viewport) | 980 px |
| Sau khi sửa (có thẻ viewport) | 390 px |

Khi thiếu thẻ viewport, trình duyệt điện thoại dựng trang ở bề rộng mặc định 980 px rồi thu nhỏ cho vừa màn hình, nên chữ rất nhỏ.

## 2. Bề rộng mỗi ảnh trong `.photo-list` (`index.html`)

| Khung nhìn | Bố cục | Bề rộng mỗi ảnh |
|---|---|---|
| 390 px | Mỗi ảnh một dòng | 358 px |
| 768 px | Ba ảnh một hàng | 234.7 px |
| 1280 px | Ba ảnh một hàng | 405.3 px |

Cách tính: `main` đệm mỗi bên 16 px, khoảng cách giữa hai ảnh là 1rem = 16 px.

- 390 px: 390 - 32 = 358 px.
- 768 px: (768 - 32 - 2 × 16) / 3 ≈ 234.7 px.
- 1280 px: (1280 - 32 - 2 × 16) / 3 ≈ 405.3 px.
