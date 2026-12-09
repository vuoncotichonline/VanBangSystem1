# PROJECT_STATUS - Hệ thống quản lý và tra cứu văn bằng

## Thông tin dự án
- **Tên dự án:** Hệ thống quản lý và tra cứu văn bằng
- **Mục tiêu:** Xây dựng hệ thống quản lý toàn vòng đời văn bằng cho một trường/trung tâm đào tạo duy nhất (không multi-tenant), bao gồm: quản lý người dùng, học viên, khóa học, ghi danh, kết quả, tốt nghiệp, loại/mẫu văn bằng, cấp phát, điều chỉnh, thu hồi, cấp lại, xuất PDF, tra cứu công khai bằng mã số văn bằng, báo cáo và nhật ký hoạt động.

## Kiến trúc công nghệ đã thống nhất
- Frontend: Next.js, React, TypeScript, Tailwind CSS
- Backend: Python, Django, Django REST Framework
- Database: MySQL 8.4 LTS
- Background: Redis, Celery
- Deployment: Docker Compose, Nginx, Ubuntu VPS
- Kiến trúc: Một trường duy nhất, Django xử lý nghiệp vụ, Next.js giao diện, MySQL 8.4 LTS CSDL chính

## Giai đoạn phát triển hiện tại
- Giai đoạn 0: Thiết kế và lập kế hoạch (đang thực hiện)
- Chưa tạo mã nguồn ứng dụng
- Chưa cài package
- Chưa tạo database hoặc Docker
- Chưa triển khai VPS

## Nhiệm vụ đang thực hiện
- TASK-009A: C-01, C-02, C-03, C-04 đã hoàn thành và **được Independent Code Reviewer APPROVED**. Chờ Project Owner xem xét phê duyệt tổng thể.
- TASK-009A-SYSTEM-SETTINGS: Bổ sung yêu cầu System Settings vào ARCHITECTURE.md section 7.9; đang chờ Code Reviewer đánh giá độc lập.
- ARCHITECTURE-REVIEW-FIX-01: Điều chỉnh ARCHITECTURE.md theo quyết định Project Owner tại §11 (enum adjustment_reason/replacement_reason, xóa học viên/loại văn bằng, mã hóa backup, chuẩn hóa API permissions, test cases security/backup/restore). Đã hoàn thành chỉnh sửa tài liệu, chờ Independent Review lần hai.
- Chưa bắt đầu M1.
- Chưa được ghi nhận TASK-009A là APPROVED (tổng thể).

## Agent phụ trách từng nhiệm vụ
| Nhiệm vụ | Agent phụ trách | Trạng thái |
|----------|-----------------|------------|
| Thiết lập cơ chế quản lý tiến độ | project-manager | completed |

## Nhiệm vụ đã hoàn thành
1. Tạo AGENTS.md tại thư mục gốc workspace (205 dòng, 11 mục sau khi bổ sung mục 11 quản lý tiến độ)
2. Tạo 6 Custom Agent trong .kilo/agent/ (project-manager, backend-developer, frontend-developer, qa-tester, debugger, code-reviewer)
3. Kiểm tra gọi thành công toàn bộ 5 Custom Subagent qua Task tool

## Nhiệm vụ đang chờ
1. Xây dựng backend API (auth, users, students, courses, classes, enrollments, results, graduations, diplomas, verification, audit)
2. Xây dựng frontend Next.js (trang quản trị, trang tra cứu công khai)
3. Thiết kế cơ sở dữ liệu MySQL 8.4 LTS
4. Cấu hình Docker Compose, Redis, Celery, Nginx
5. Kiểm thử và nghiệm thu
6. TASK-009A-C-01 (MySQL checklist §13.3): Hoàn thành, **Independent Code Reviewer APPROVED**, chờ Project Owner phê duyệt
7. TASK-009A-C-02 (Phân tách lịch sử R1/R2): Hoàn thành, **Independent Code Reviewer APPROVED**, chờ Project Owner phê duyệt
8. TASK-009A-C-03 (Loại bỏ QR khỏi ARCHITECTURE.md): Hoàn thành, **Independent Code Reviewer APPROVED**, chờ Project Owner phê duyệt
9. TASK-009A-C-04 (Đặc tả tra cứu công khai diploma_number): Hoàn thành, **Independent Code Reviewer APPROVED**, chờ Project Owner phê duyệt
10. TASK-009A-SYSTEM-SETTINGS: Bổ sung System Settings vào kiến trúc (Execution: completed; Code Review: WAITING FOR CODE REVIEW)

## Lỗi hoặc vấn đề chưa giải quyết
- kilo CLI không có sẵn trong PATH, không thể xác minh custom agent registration qua command line
- Chưa có domain triển khai chính thức cho production (sử dụng domain phát triển `https://thanhcomputer.zapto.org/`)

## Bước tiếp theo cần thực hiện
- Chờ Project Owner xem xét và phê duyệt TASK-009A (C-01, C-02, C-03, C-04 đã Independent Code Reviewer APPROVED).
- Nếu Project Owner phê duyệt, TASK-009A được coi là hoàn tất.
- Chỉ bắt đầu M1 sau khi Project Owner phê duyệt kiến trúc và xác nhận các điều kiện còn mở cần thiết.
- TASK-009A-SYSTEM-SETTINGS vẫn chờ Code Reviewer đánh giá độc lập (khác TASK-009A C-01-C-04).
