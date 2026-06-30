# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

---

## 1. Prompt tối ưu cho Antigravity

```text
Vai trò:
Bạn là một Senior System Architect chuyên thiết kế Non-Functional Requirements (NFR) cho hệ thống thương mại điện tử quy mô lớn, có khả năng chịu tải cao và yêu cầu bảo mật nghiêm ngặt.

Mục tiêu:
Xây dựng bộ đặc tả NFR cho hệ thống Guai-api, đảm bảo hệ thống có thể vận hành ổn định trong các sự kiện traffic lớn, đồng thời tối ưu hiệu năng và bảo mật.

Ngữ cảnh:
Guai-api là backend service của hệ thống Shop AI, xử lý các nghiệp vụ quan trọng như tra cứu sản phẩm, giỏ hàng và xác thực JWT. Hệ thống dự kiến phải chịu tải cao theo kiểu flash sale.

Ràng buộc:
- NFR phải có chỉ số đo lường cụ thể (metrics-based).
- Không mô tả chức năng nghiệp vụ (functional behavior).
- Phải đưa ra đề xuất kỹ thuật rõ ràng, có thể triển khai thực tế.
- Mỗi yêu cầu phải gắn với một tiêu chí kiểm thử (measurable acceptance criteria).

Yêu cầu bắt buộc phân tích 3 nhóm sau:

1. Response Time:
- Các endpoint tra cứu sản phẩm (/products, /products/{id}, search API)
- Đưa ra SLA cụ thể (ms)
- Phân loại theo tải (normal vs peak load)

2. Database Performance (MySQL):
- Đề xuất chiến lược indexing cho bảng Product, Cart, User
- Phân tích query hot path
- Đề xuất tối ưu (composite index, covering index nếu cần)

3. JWT Security & Latency:
- Thời gian cấp JWT và verify JWT
- Độ trễ chấp nhận được cho authentication flow
- Cơ chế giảm latency (cache, stateless validation, signature optimization)

Định dạng đầu ra:
- Bảng NFR dạng Markdown Table với các cột:
  - NFR-ID
  - Category
  - Requirement Description
  - Metric / Threshold
  - Acceptance Criteria
  - Notes / Technical Recommendation

| NFR-ID | Category | Requirement Description | Metric / Threshold | Acceptance Criteria | Notes / Technical Recommendation |
|--------|----------|------------------------|--------------------|---------------------|----------------------------------|
| NFR-01 | Performance (API Response Time) | API tra cứu danh sách sản phẩm phải phản hồi nhanh trong điều kiện tải bình thường | ≤ 200ms (normal load), ≤ 500ms (peak load) | 95% request nằm trong ngưỡng SLA | Sử dụng caching (Redis), pagination, lazy loading |
| NFR-02 | Performance (Product Detail API) | API chi tiết sản phẩm phải tối ưu cho truy vấn đơn | ≤ 150ms | 99% request đạt SLA | Index product_id, cache product detail |
| NFR-03 | Database (MySQL Indexing) | Tối ưu truy vấn bảng Product theo category và price | Query time giảm ≥ 40% so với baseline | Explain plan không có full table scan | Composite index (category_id, price), covering index cho search |
| NFR-04 | Database (Cart Optimization) | Truy vấn giỏ hàng theo userId phải tối ưu hóa truy xuất | ≤ 100ms | 95% query dưới ngưỡng | Index (user_id, product_id), tránh N+1 query |
| NFR-05 | Security (JWT Issuance) | Thời gian tạo JWT phải tối ưu để không ảnh hưởng login flow | ≤ 50ms | 99% authentication request đạt SLA | Sử dụng HMAC SHA-256, tránh encrypt payload lớn |
| NFR-06 | Security (JWT Validation) | Xác thực JWT phải đảm bảo nhanh và an toàn | ≤ 20ms | Middleware auth không gây bottleneck | Stateless validation, cache public key nếu dùng RSA |
| NFR-07 | System Scalability | Hệ thống phải chịu được tải cao trong flash sale | ≥ 10,000 concurrent users | Không crash hoặc degrade > 20% SLA | Load balancing + horizontal scaling |
| NFR-08 | Reliability | Hệ thống phải đảm bảo ổn định khi database quá tải | Error rate < 1% | Auto fallback hoặc retry mechanism hoạt động | Circuit breaker pattern + connection pool tuning |