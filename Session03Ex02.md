# Bài tập 2: HTTP Request / Response và các thành phần

## Câu 1: Các thành phần trong HTTP Request

### Ví dụ cấu trúc HTTP Request

```http
POST /api/sanpham HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json

{
   "ten": "Laptop",
   "gia": 1500
}
```

---

## Các thành phần của HTTP Request

### 1. Method

```http
POST
```

- Là phương thức gửi request.
- `POST` dùng để gửi dữ liệu lên server để tạo mới dữ liệu.

---

### 2. URL

```http
/api/sanpham
```

- Là địa chỉ tài nguyên mà client muốn truy cập.
- Trong ví dụ này là API quản lý sản phẩm.

---

### 3. Headers

#### Host

```http
Host: localhost:8080
```

Ý nghĩa:

- Xác định địa chỉ server nhận request.
- `localhost:8080` nghĩa là server chạy trên máy local cổng 8080.

---

#### Content-Type

```http
Content-Type: application/json
```

Ý nghĩa:

- Cho server biết dữ liệu gửi lên đang ở định dạng nào.
- Ở đây là dữ liệu JSON.

---

#### Accept

```http
Accept: application/json
```

Ý nghĩa:

- Client mong muốn nhận dữ liệu phản hồi dưới dạng JSON.

---

### 4. Body

```json
{
  "ten": "Laptop",
  "gia": 1500
}
```

Ý nghĩa:

- Chứa dữ liệu gửi lên server.
- Trong ví dụ là thông tin sản phẩm mới.

---

# Câu 2: Các thành phần trong HTTP Response

## Ví dụ HTTP Response

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
   "message": "Tạo sản phẩm thành công"
}
```

---

## Các thành phần của HTTP Response

### 1. Status Line

```http
HTTP/1.1 201 Created
```

Bao gồm:

- Phiên bản HTTP: `HTTP/1.1`
- Mã trạng thái: `201`
- Thông báo trạng thái: `Created`

---

### 2. Headers

```http
Content-Type: application/json
```

Ý nghĩa:

- Cho client biết dữ liệu trả về là JSON.

---

### 3. Body

```json
{
  "message": "Tạo sản phẩm thành công"
}
```

Ý nghĩa:

- Chứa dữ liệu server trả về cho client.

---

## Mã trạng thái 201 Created thuộc nhóm nào?

- `201 Created` thuộc nhóm **2xx (Success)**.

### Ý nghĩa:

- Request đã được xử lý thành công.
- Server đã tạo mới tài nguyên thành công.

---

# Câu 3

Nếu client gửi:

```http
GET /api/sanpham/999
```

nhưng sản phẩm không tồn tại thì server sẽ trả về:

```http
404 Not Found
```

### Giải thích:

- `404` nghĩa là không tìm thấy tài nguyên mà client yêu cầu.
- Trong trường hợp này sản phẩm có id `999` không tồn tại trong hệ thống.

---

# Câu 4

Khi server gặp lỗi xử lý không xác định thì thường dùng mã:

```http
500 Internal Server Error
```

### Ý nghĩa:

- Đây là lỗi phía server.
- Server gặp sự cố trong quá trình xử lý request nhưng không xác định được lỗi cụ thể.
