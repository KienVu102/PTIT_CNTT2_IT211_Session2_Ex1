# http://localhost:8080/api/v1/products/hot-products
# Phần 1 - Phân tích logic: Nguyên nhân gốc rễ của vấn đề

Mặc dù trong code đã khởi tạo danh sách `List<Product>` và thêm các sản phẩm vào, nhưng các ứng dụng client (Frontend, Mobile) không thể nhận và phân tích cú pháp (parse) được dữ liệu. Nguyên nhân gốc rễ nằm ở dòng lệnh:

```java
return products.toString();
```

## Phân tích chi tiết lỗi

### 1. Sai định dạng dữ liệu trả về
Phương thức `toString()` mặc định của một List trong Java sẽ nối các phần tử lại và bọc trong cặp dấu ngoặc vuông `[...]`, đồng thời phân tách nhau bằng dấu phẩy. Bản chất của chuỗi trả về lúc này chỉ là một Plain Text (Chuỗi văn bản thuần túy) có dạng:

```
[PackageName.Product@hashcode1, PackageName.Product@hashcode2]
```

(nếu chưa override `toString()` ở lớp Product), hoặc một chuỗi văn bản thô tự chế không tuân theo đúng đặc tả cấu trúc JSON.

### 2. Client không thể parse
Các ứng dụng Client luôn kỳ vọng nhận được một chuỗi dữ liệu định dạng JSON chuẩn (chuỗi có cấu trúc mã hóa dạng cặp `key: value` như `[{"id":"HP001", "name":"...", "price":...}]`). Khi nhận về một chuỗi văn bản không đúng cú pháp JSON, bộ chuyển đổi của Client sẽ tung lỗi hệ thống (ví dụ: `JSONParseException`), dẫn đến việc không đọc được dữ liệu và không hiển thị được sản phẩm lên giao diện.

### 3. Cơ chế hoạt động của Spring Framework
Bản chất annotation `@RestController` đã được tích hợp sẵn `@ResponseBody`. Khi chúng ta khai báo kiểu trả về của hàm là `String`, Spring Boot hiểu rằng lập trình viên muốn trả về một chuỗi văn bản thô trực tiếp, nên nó sẽ bỏ qua bộ chuyển đổi dữ liệu tự động sang JSON (Jackson Converter) và gửi thẳng chuỗi `products.toString()` về phía client.