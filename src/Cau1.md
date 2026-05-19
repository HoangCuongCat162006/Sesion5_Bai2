# Bài tập 2: Thiết kế REST API hệ thống mượn sách

## I. Mục tiêu

Thiết kế REST API cho hệ thống quản lý Sách (Book) và Thẻ mượn (Loan).

Thông tin Book:
- id
- title
- author
- year
- quantity

Thông tin Loan:
- id
- bookId
- borrowerName
- borrowDate
- returnDate

---

# II. Thiết kế REST API

| Chức năng | Method | URL | Query params | Status thành công | Status lỗi |
|---|---|---|---|---|---|
| Lấy danh sách sách | GET | /books | ?page=1&limit=10&author=... | 200 OK | 400 Bad Request |
| Lấy chi tiết sách | GET | /books/{id} | Không có | 200 OK | 404 Not Found |
| Thêm sách mới | POST | /books | Không có | 201 Created | 400 Bad Request |
| Cập nhật toàn bộ sách | PUT | /books/{id} | Không có | 200 OK | 404 Not Found |
| Cập nhật số lượng sách | PATCH | /books/{id}/quantity | Không có | 200 OK | 400 Bad Request |
| Xóa sách | DELETE | /books/{id} | Không có | 204 No Content | 404 Not Found |
| Lấy danh sách thẻ mượn của sách | GET | /books/{id}/loans | ?page=1&limit=5 | 200 OK | 404 Not Found |
| Tạo thẻ mượn mới | POST | /loans | Không có | 201 Created | 400 Bad Request |
| Trả sách | PATCH | /loans/{id}/return | Không có | 200 OK | 404 Not Found |

---

# III. Ví dụ API

## Lấy sách theo tác giả

```http
GET /books?author=Nguyễn Nhật Ánh
```

---

## Thêm sách mới

```http
POST /books
```

Body JSON:

```json
{
  "title": "Dế Mèn Phiêu Lưu Ký",
  "author": "Tô Hoài",
  "year": 2020,
  "quantity": 10
}
```

---

## Tạo thẻ mượn

```http
POST /loans
```

Body JSON:

```json
{
  "bookId": 1,
  "borrowerName": "Nguyễn Văn A",
  "borrowDate": "2026-05-20"
}
```

---

## Trả sách

```http
PATCH /loans/1/return
```

Body JSON:

```json
{
  "returnDate": "2026-05-25"
}
```