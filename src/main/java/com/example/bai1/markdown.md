## 1. Tại sao gọi là "Starter"?

`spring-boot-starter-web` được gọi là một **Starter** vì nó đóng vai trò là một **Dependency Descriptor** (Bộ mô tả phụ thuộc) tập trung. Thay vì bạn phải tự tay nhặt nhạnh từng "linh kiện" nhỏ lẻ để xây dựng một ứng dụng Web, Spring Boot cung cấp cho bạn một "bộ kit" có sẵn.



**Các đặc điểm chính của Starter:**
* **Tiện lợi (Convenience):** Chỉ cần một khai báo duy nhất để bắt đầu dự án Web (MVC, REST, Tomcat).
* **Quản lý phiên bản (Version Management):** Giúp tránh tình trạng "Jar Hell" (xung đột phiên bản) vì Spring Boot đã kiểm thử các phiên bản thư viện này hoạt động tốt với nhau.
* **Cấu hình tự động (Auto-configuration):** Tự động thiết lập các Bean cần thiết ngay khi thư viện xuất hiện trong dự án.

## 2. Nó giúp chúng ta không phải khai báo những thư viện nhỏ lẻ nào?

Khi sử dụng `spring-boot-starter-web`, bạn đã ngầm bao gồm khoảng **30+ thư viện con**. Nếu không có nó, bạn sẽ phải tự khai báo thủ công trong file `pom.xml` hoặc `build.gradle` các thành phần sau:

### A. Web & MVC Framework
* `spring-web`: Các cấu phần cốt lõi cho HTTP và Web.
* `spring-webmvc`: Framework MVC để điều hướng (DispatcherServlet, Controllers).

### B. Embedded Servlet Container (Server tích hợp)
* `spring-boot-starter-tomcat`: Cung cấp **Tomcat** tích hợp để ứng dụng có thể chạy độc lập như một file `.jar` mà không cần cài Web Server bên ngoài.

### C. JSON Processing (Xử lý dữ liệu)
* **Jackson Ecosystem**: Bao gồm `jackson-databind`, `jackson-datatype-jdk8`, `jackson-module-parameter-names`. Đây là bộ máy giúp chuyển đổi Java Object sang JSON và ngược lại.

### D. Logging & Validation
* `spring-boot-starter-logging`: Tự động cấu hình **Logback** và **SLF4J**.
* `hibernate-validator`: Thư viện tiêu chuẩn để kiểm tra dữ liệu đầu vào (ví dụ: `@NotNull`, `@Min`, `@Max`).

## Bảng tóm tắt các phụ thuộc chính

| Tính năng | Thư viện nhỏ lẻ tiêu biểu |
| :--- | :--- |
| **Routing & REST** | `spring-web`, `spring-webmvc` |
| **Server** | `tomcat-embed-core`, `tomcat-embed-websocket` |
| **Data Binding** | `jackson-databind`, `jackson-annotations` |
| **Logging** | `logback-classic`, `log4j-to-slf4j` |
| **Tiện ích Core** | `spring-core`, `spring-context`, `spring-aop` |

---

> **Lưu ý:** Nếu bạn muốn sử dụng server khác như **Jetty** hoặc **Undertow**, bạn chỉ cần "exclude" (loại bỏ) Tomcat ra khỏi Starter này và thêm Starter của server mong muốn vào.