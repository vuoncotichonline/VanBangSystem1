# ARCHITECTURE.md - Thiết kế kiến trúc tổng thể

Hệ thống quản lý và tra cứu văn bằng (một trường/trung tâm đào tạo duy nhất, không multi-tenant)

## 1. Kiến trúc hệ thống

### 1.1 Mô hình tổng thể (3-tier monolithic)

```
┌─────────────────────────────────────────────────────────────────┐
│                      Client (Browser)                            │
│              Next.js + React + TypeScript                         │
│  - Trang quản trị Admin (cần đăng nhập, RBAC)                    │
│  - Trang Staff (tạo hồ sơ, gửi yêu cầu phê duyệt)                │
│  - Trang tra cứu công khai (SSR/SSG, không cần đăng nhập)        │
└──────────────────────────────┬───────────────────────────────────┘
                               │ HTTPS / JSON
                               │ Next.js gọi trực tiếp Django API  │
                               │ (không dùng Next.js API Routes    │
                               │  làm tầng backend nghiệp vụ)      │
┌──────────────────────────────▼───────────────────────────────────┐
│                      Nginx (Reverse Proxy)                        │
│  - Port 80/443, SSL termination                                   │
│  - Forward /api/* → Django (port 8000)                            │
│  - Forward / → Next.js (port 3000)                                │
│  - Rate limiting, CORS, security headers (CSP, HSTS, X-Frame)    │
│  - Serve static files (Next.js build)                             │
│  - KHÔNG serve trực tiếp file PDF từ thư mục media/private        │
└──────────────────────────────┬───────────────────────────────────┘
                               │
              ┌─────────────────┴─────────────────┐
              │                                   │
     ┌────────▼────────┐           ┌─────────────▼─────────────┐
     │   Next.js App   │           │     Django + DRF          │
     │   Port 3000     │           │      Port 8000            │
     │ (frontend only) │           │ (toàn bộ nghiệp vụ + API)   │
     └─────────────────┘           └─────────────┬───────────────┘
                                                 │
                    ┌────────────────────────────┼────────────────────────────┐
                    │                            │                            │
         ┌──────────▼──────────┐  ┌────────────▼────────────┐ ┌───────────▼───────────┐
│   MySQL 8.4 LTS     │  │        Redis 7          │ │      Celery Worker    │
          │   Port 3306         │  │      Port 6379          │ │ (email, sync,     │
          │ (CSDL chính, ACID)  │  │ (broker + backend Celery)│ │  backup, audit cleanup)│
         └─────────────────────┘  └─────────────────────────┘ └───────────────────────┘
```

### 1.2 Vai trò từng thành phần

| Thành phần | Vai trò |
|------------|---------|
| Next.js | Chỉ đảm nhận giao diện. Gọi Django REST API qua HTTP (server-side fetch hoặc client-side fetch). Không xử lý nghiệp vụ, không thao tác trực tiếp database. Giao diện chỉ hiển thị tiếng Việt. |
| Django + DRF | Tầng backend nghiệp vụ duy nhất. Xử lý xác thực, phân quyền RBAC, business logic, ORM, API REST, audit log, sinh mã văn bằng, xuất PDF on-demand, quản lý backup. |
| MySQL 8.4 LTS | Cơ sở dữ liệu chính. Lưu toàn bộ dữ liệu nghiệp vụ, toàn vẹn ACID. Lưu đủ dữ liệu của từng lần cấp phát để tái tạo PDF nhất quán. |
| Redis | Broker và result backend cho Celery. Cache tra cứu công khai (có invalidation). Lưu blacklist refresh token. |
| Celery | Xử lý tác vụ nền: gửi email, sync dữ liệu, backup tự động một lần mỗi ngày vào cuối ngày (giữ tối đa 180 bản, tương ứng 180 ngày), dọn dẹp audit log (quá 6 tháng). Không block request HTTP. Task idempotent, dùng `transaction.on_commit`. Retry policy: tối đa 3 lần, backoff mũ (2^retry_count giây), sau khi hết retry chuyển vào dead-letter queue. |
| Nginx | Reverse proxy, SSL termination, rate limiting, CORS, bảo mật header, serve static files. KHÔNG serve trực tiếp file PDF. |

### 1.3 Nguyên tắc giao tiếp

- Next.js ↔ Django: HTTP REST API (JSON), base URL `https://thanhcomputer.zapto.org/api/v1/`
- Xác thực: JWT Access Token + Refresh Token trong **HttpOnly Secure Cookie** (SameSite=Strict). Không dùng Bearer token trong body/URL làm chiến lược chính.
- Django ↔ MySQL 8.4 LTS: Django ORM (không raw SQL trừ khi bắt buộc và đã tham số hóa)
- Django ↔ Redis/Celery: async task queue cho tác vụ nền
- Nginx điều hướng: `/api/*` → Django, `/` → Next.js
- Múi giờ hệ thống: `Asia/Ho_Chi_Minh` (UTC+7). Tất cả timestamp lưu UTC, hiển thị theo múi giờ này.

---

## 2. Thiết kế cơ sở dữ liệu

### 2.1 Nguyên tắc

- Phân biệt **tài khoản đăng nhập (User)** và **hồ sơ học viên (Student)**. Một học viên có thể chưa có tài khoản đăng nhập; một staff/admin không nhất thiết là học viên.
- Văn bằng đã phát hành: Admin có toàn quyền sửa/xóa theo quyết định quyền Admin tuyệt đối (xem mục 5.3). Hệ thống **KHÔNG** tự động cấm xóa vật lý văn bằng do Admin, nhưng Admin phải hiểu rủi ro: tra cứu công khai sẽ trả về "không tìm thấy" nếu văn bằng đã bị xóa.
- Mã số văn bằng duy nhất theo định dạng `HV + DDMMYYYY + 6 chữ số ngẫu nhiên` (ví dụ `HV08122026001234`). UNIQUE constraint ở MySQL 8.4 LTS.
- Mọi thay đổi quan trọng đối với văn bằng được ghi lịch sử (append-only đối với người thường; Admin có quyền sửa/xóa lịch sử theo quyết định mới).
- Môn học/học phần là thực thể riêng, không lưu tên môn thẳng vào bảng kết quả.
- Mỗi môn học chỉ thuộc **một** chương trình đào tạo (khóa học). `course_id` trong bảng môn học là khóa ngoại bắt buộc. Không tạo quan hệ nhiều-nhiều giữa môn học và chương trình đào tạo.
- Hệ thống chỉ sử dụng ngôn ngữ tiếng Việt. Không có i18n, không có module quản lý ngôn ngữ.

### 2.2 Danh sách bảng quan trọng

#### Nhóm xác thực và phân quyền

**accounts_user**
- id (PK), email (UNIQUE NOT NULL), password_hash (NOT NULL), full_name, phone, is_active, is_staff, created_at, updated_at

**accounts_role**
- id (PK), name, code (UNIQUE), description

**accounts_permission**
- id (PK), name, code (UNIQUE), module, action (view/add/change/delete/export/verify)

**accounts_user_role**
- user_id (FK → accounts_user), role_id (FK → accounts_role), UNIQUE(user_id, role_id)

**accounts_role_permission**
- role_id (FK → accounts_role), permission_id (FK → accounts_permission), UNIQUE(role_id, permission_id)

#### Nhóm học viên và đào tạo

**students_student** (hồ sơ học viên, riêng biệt với User)
- id (PK), user_id (FK → accounts_user, NULLABLE UNIQUE), student_code (UNIQUE NOT NULL), full_name, dob, gender, id_card (UNIQUE), address, email, phone, photo_url, created_at, updated_at

**courses_course** (chương trình đào tạo / khóa học)
- id (PK), code (UNIQUE), name, description, duration_weeks, credits, is_active, created_at

**courses_subject** (môn học / học phần)
- id (PK), course_id (FK → courses_course NOT NULL), code, name, credits, is_active, UNIQUE(course_id, code)
- Quy tắc: Mỗi môn học chỉ thuộc một chương trình đào tạo (course_id NOT NULL). Không quan hệ nhiều-nhiều.

**courses_class** (lớp học)
- id (PK), course_id (FK → courses_course NOT NULL), code (UNIQUE), name, start_date, end_date, max_students, status (planned/ongoing/completed/closed), created_at

**enrollments_enrollment** (ghi danh)
- id (PK), student_id (FK → students_student NOT NULL), class_id (FK → courses_class NOT NULL), enrollment_date, status (enrolled/dropped/completed/suspended), created_at, UNIQUE(student_id, class_id)

#### Nhóm kết quả và tốt nghiệp

**results_result** (điểm số)
- id (PK), enrollment_id (FK → enrollments_enrollment NOT NULL), subject_id (FK → courses_subject NOT NULL), score (DECIMAL(4,2)), grade (VARCHAR(5)), exam_date, created_at, updated_at, UNIQUE(enrollment_id, subject_id)
- Quy tắc kiểm tra: `subject.course_id` phải khớp `enrollment.class.course_id`. Kết quả chỉ được ghi nhận cho môn học hợp lệ thuộc chương trình đào tạo của lớp/sinh viên tương ứng.

**graduations_graduation** (xét tốt nghiệp)
- id (PK), student_id (FK → students_student NOT NULL), class_id (FK → courses_class NOT NULL), graduation_date, gpa (DECIMAL(4,2)), honor, status (pending/approved/rejected), approved_by (FK → accounts_user NULLABLE), approved_at (TIMESTAMP NULLABLE), created_at, UNIQUE(student_id, class_id)
- Ràng buộc: khi `status = approved` thì `approved_by` NOT NULL.

#### Nhóm văn bằng (cốt lõi)

**diplomas_diplomatype** (loại văn bằng)
- id (PK), code (UNIQUE), name, description, validity_years (NULLABLE), is_active, created_at

**diplomas_diplomatemplate** (mẫu văn bằng)
- id (PK), type_id (FK → diplomas_diplomatype NOT NULL), name, template_file, fields_config (JSON), is_active, created_at

**diplomas_diploma** (văn bằng đã cấp)
- id (PK)
- diploma_number (VARCHAR NULLABLE, UNIQUE khi có giá trị): Mã số văn bằng theo định dạng `HV + DDMMYYYY + 6 chữ số ngẫu nhiên` (ví dụ `HV08122026001234`). Cho phép NULL khi `workflow_status = draft`/`pending_approval`/`approved`. Bắt buộc unique khi `workflow_status = issued`. Phần ngày lấy từ `issue_date` (múi giờ Asia/Ho_Chi_Minh). Phần số ngẫu nhiên luôn đủ 6 chữ số, bao gồm số 0 ở đầu.
- student_id (FK → students_student NOT NULL)
- type_id (FK → diplomas_diplomatype NOT NULL)
- template_id (FK → diplomas_diplomatemplate NULLABLE)
- graduation_id (FK → graduations_graduation NULLABLE): Liên kết quyết định tốt nghiệp gốc
- issuing_unit (VARCHAR NOT NULL): Đơn vị cấp văn bằng (được hiển thị khi tra cứu công khai)
- issue_date (DATE NULLABLE): Ngày cấp. Cho phép NULL khi draft; bắt buộc khi `workflow_status = issued`.
- **workflow_status** (VARCHAR NOT NULL): `draft` \| `pending_approval` \| `approved` \| `issued` — Trạng thái xử lý hồ sơ
- **legal_status** (VARCHAR NOT NULL): `draft` (chưa phát hành), `valid` (hiệu lực), `revoked` (đã thu hồi) — `superseded` không được sử dụng trong quy trình hiện tại (điều chỉnh giữ bản cũ `valid`, cấp lại và thu hồi chuyển bản cũ thành `revoked`).
- **change_type** (VARCHAR NOT NULL): `none` (bản đầu) \| `initial_issue` \| `adjustment` \| `reissue` \| `revocation` — Loại nghiệp vụ phát sinh bản ghi này
- **replacement_reason** (VARCHAR NULLABLE): `DAMAGED` \| `LOST` \| `ILLEGIBLE` \| `ADMINISTRATIVE_REPLACEMENT` \| `OTHER` — Nguyên nhân cấp lại/thay thế (chỉ có giá trị khi `change_type` = `reissue`; nếu chọn `OTHER` bắt buộc nhập mô tả)
- adjustment_reason (VARCHAR, NULLABLE khi change_type ≠ adjustment, bắt buộc khi change_type = adjustment): `CORRECTION_PERSONAL_INFO` \| `CORRECTION_ACADEMIC_INFO` \| `CORRECTION_DIPLOMA_INFO` \| `CORRECTION_ADMINISTRATIVE_ERROR` \| `OTHER` — Lý do điều chỉnh văn bằng (chỉ có giá trị khi `change_type` = `adjustment`)
- original_diploma_id (FK → diplomas_diploma NULLABLE SELF, ON DELETE SET NULL): Văn bằng gốc đầu tiên trong chuỗi (có thể bị Admin sửa/xóa liên kết theo mục 5.3).
- replacement_of_diploma_id (FK → diplomas_diploma NULLABLE SELF, ON DELETE SET NULL): Văn bằng ngay trước đó bị thay thế (**chỉ dùng cho `change_type = reissue`**, dùng để duyệt ngược). Khi `change_type = adjustment` thì phải là NULL.
- superseded_by_diploma_id (FK → diplomas_diploma NULLABLE SELF, ON DELETE SET NULL): Văn bằng mới hơn thay thế bản này (dùng để duyệt xuôi, cập nhật trên bản cũ khi có bản mới thay thế do adjustment hoặc reissue)
- created_by (FK → accounts_user NULLABLE): Người tạo bản ghi diploma (khai báo ban đầu)
- issued_by (FK → accounts_user NULLABLE): Người thực hiện phát hành
- approved_by (FK → accounts_user NULLABLE): Người phê duyệt (nếu có quy trình phê duyệt, phải khác created_by)
- approved_at (TIMESTAMP NULLABLE): Thời điểm phê duyệt
- issued_at (TIMESTAMP NULLABLE): Thời điểm thực tế thực hiện thao tác cấp văn bằng (phân biệt với `issue_date` là ngày cấp). Có giá trị khi `workflow_status = issued`.
- is_deleted (BOOLEAN NOT NULL, mặc định false): Đánh dấu bản ghi đã bị xóa mềm (Soft Delete). Dữ liệu vẫn còn trong database, không hiển thị trong danh sách thông thường, không làm mất các quan hệ FK.
- deleted_at (TIMESTAMP NULLABLE): Thời điểm thực hiện xóa mềm. Có giá trị khi `is_deleted = true`.
- deleted_by (FK → accounts_user NULLABLE): Admin thực hiện xóa mềm (dùng cho audit log).
- created_at, updated_at (TIMESTAMP NOT NULL)

**Quy tắc tương tác giữa các trường:**

| workflow_status | legal_status | change_type | Ý nghĩa |
|-----------------|--------------|-------------|---------|
| draft | draft | none | Bản nháp chưa phát hành |
| pending_approval | draft | initial_issue | Đang chờ phê duyệt |
| approved | draft | initial_issue | Đã phê duyệt, chưa phát hành thực tế |
| issued | valid | initial_issue | Văn bằng đã cấp (hiệu lực) |
| issued | valid | adjustment | Bản điều chỉnh (mới), bản cũ vẫn tồn tại, KHÔNG thu hồi |
| issued | valid | reissue | Bản cấp lại (mới), bản cũ chuyển `legal_status = revoked` |
| issued | revoked | revocation | Văn bằng đã thu hồi |

**Quy tắc cập nhật khi điều chỉnh / cấp lại (trong cùng transaction):**

1. **Điều chỉnh (`change_type = adjustment`):** Tạo bản diploma mới, `change_type = adjustment`, `legal_status = valid`, `replacement_of_diploma_id` phải là NULL. Gán `original_diploma_id` từ bản cũ. Đồng thời gán `superseded_by_diploma_id` trên bản cũ trỏ về bản mới. Bản cũ giữ nguyên `legal_status` (ví dụ `valid`), KHÔNG tự động thu hồi. Lưu lý do điều chỉnh vào `adjustment_reason`. Tạo bản ghi history.

2. **Cấp lại (`change_type = reissue`):** Tạo văn bằng mới với `diploma_number` mới (theo định dạng `HV + DDMMYYYY + 6 chữ số`), `change_type = reissue`, `legal_status = valid`. Gán `replacement_of_diploma_id` = id bản cũ ngay trước đó, `original_diploma_id` copy từ bản cũ. Đồng thời gán `superseded_by_diploma_id` trên bản cũ trỏ về bản mới. **Bản cũ chuyển `legal_status = revoked`** (cố định, không phụ thuộc lý do cấp lại). Lưu lý do cấp lại vào `replacement_reason`, ghi người quyết định, thời điểm.

3. **Thu hồi (`change_type = revocation`):** Cập nhật bản ghi hiện tại: `workflow_status` giữ nguyên `issued`, `legal_status = revoked`, `change_type = revocation` (cập nhật chỗ cũ, KHÔNG tạo bản diploma mới). Ghi lý do, người quyết định, thời điểm vào `diplomas_diplomahistory`. Không xóa vật lý (trừ khi Admin trực tiếp can thiệp theo mục 5.3).

**diplomas_diplomahistory** (lịch sử thay đổi, append-only đối với người thường; Admin có quyền sửa/xóa theo mục 5.3)
- id (PK), diploma_id (FK → diplomas_diploma NULLABLE, ON DELETE SET NULL), action (`initial_issue` \| `adjustment` \| `reissue` \| `revocation` \| `workflow_transition`)
- old_workflow_status, new_workflow_status (tách riêng)
- old_legal_status, new_legal_status (tách riêng)
- changed_by (FK → accounts_user NULLABLE): Người thực hiện thao tác
- decision_by (FK → accounts_user NULLABLE): Người quyết định trạng thái pháp lý
- decision_at (TIMESTAMP NULLABLE): Thời điểm quyết định
- replacement_reason (VARCHAR NULLABLE): Copy từ diploma khi áp dụng
- old_values (JSON NULLABLE), new_values (JSON NULLABLE): Snapshot toàn bộ fields thay đổi
- created_at (INDEX)

**Lưu dữ liệu cấp phát trong MySQL 8.4 LTS:** MySQL 8.4 LTS lưu đủ dữ liệu của từng lần cấp phát (thông tin người được cấp, loại văn bằng, số hiệu, ngày cấp, đơn vị cấp, nội dung cần in, thông tin mẫu hoặc phiên bản mẫu cần thiết) trong `diplomas_diploma` và `diplomas_diplomahistory`. Dữ liệu này phục vụ tra cứu và audit. Khi xuất PDF, hệ thống luôn lấy dữ liệu hiện tại từ MySQL 8.4 LTS theo Phương án B (xem mục 7.5), không dùng dữ liệu cấp phát làm snapshot để tái tạo PDF.

#### Nhóm tra cứu và audit

**verification_verificationlog** (nhật ký tra cứu công khai)
- id (PK), diploma_number (VARCHAR INDEX), ip_address, user_agent, verified_at, result (found/not_found/revoked/reissued)

**audit_auditlog** (nhật ký hoạt động hệ thống)
- id (PK), user_id (FK → accounts_user NULLABLE), action, entity_type, entity_id (INDEX), old_values (JSON NULLABLE), new_values (JSON NULLABLE), ip_address, created_at (INDEX)
- **Không ghi:** password, access token, refresh token. Hạn chế dữ liệu cá nhân không cần thiết.
- **Quyền Admin:** Admin có quyền xem, sửa và xóa `audit_auditlog` (xem mục 5.3). Dữ liệu Audit Log **KHÔNG** bất biến — Admin có quyền sửa/xóa bất cứ lúc nào.
- **Retention:** Lưu giữ tối đa 6 tháng. Hệ thống tự động xóa các bản ghi Audit Log quá 6 tháng (qua Celery task định kỳ).

### 2.3 Index và ràng buộc quan trọng

- `diplomas_diploma.diploma_number` unique index với điều kiện `diploma_number IS NOT NULL` (đảm bảo mã văn bằng duy nhất trên toàn hệ thống; MySQL 8.4 hỗ trợ qua generated column hoặc functional index)
- `diplomas_diploma.original_diploma_id` FK tự tham chiếu (self-referential, ON DELETE SET NULL)
- `diplomas_diploma.replacement_of_diploma_id` FK tự tham chiếu (self-referential, ON DELETE SET NULL)
- `diplomas_diploma.superseded_by_diploma_id` FK tự tham chiếu (self-referential, ON DELETE SET NULL)
- `diplomas_diploma.workflow_status` INDEX
- `diplomas_diploma.legal_status` INDEX
- `diplomas_diploma.change_type` INDEX
- `verification_verificationlog.diploma_number` INDEX
- `audit_auditlog.created_at` INDEX
- `audit_auditlog.entity_type, entity_id` INDEX
- `enrollments_enrollment(student_id, class_id)` UNIQUE
- `results_result(enrollment_id, subject_id)` UNIQUE
- `students_student.student_code` UNIQUE
- `accounts_user.email` UNIQUE

**Ràng buộc CHECK (đề xuất):**
- `CHECK ((workflow_status = 'issued' AND diploma_number IS NOT NULL AND issue_date IS NOT NULL) OR (workflow_status <> 'issued' AND diploma_number IS NULL AND issue_date IS NULL))` — khi issued thì số văn bằng và ngày cấp bắt buộc; khi chưa cấp thì hai trường phải NULL.
- `CHECK (change_type != 'reissue' OR replacement_of_diploma_id IS NOT NULL)` — reissue phải liên kết bản cũ.
- `CHECK (change_type != 'adjustment' OR replacement_of_diploma_id IS NULL)` — adjustment KHÔNG được set `replacement_of_diploma_id`.
- `CHECK ((change_type = 'adjustment' AND adjustment_reason IS NOT NULL) OR (change_type <> 'adjustment' AND adjustment_reason IS NULL))` — `adjustment_reason` chỉ được có giá trị khi `change_type = adjustment`.
- `CHECK ((change_type = 'reissue' AND replacement_reason IS NOT NULL) OR (change_type <> 'reissue' AND replacement_reason IS NULL))` — `replacement_reason` chỉ được có giá trị khi `change_type = reissue`.
- `CHECK (NOT (adjustment_reason IS NOT NULL AND replacement_reason IS NOT NULL))` — không được đồng thời có giá trị cả hai trường lý do.
- `CHECK (change_type <> 'revocation' OR legal_status = 'revoked')` — thu hồi phải chuyển bản về trạng thái revoked.
- `CHECK (replacement_reason IN ('DAMAGED','LOST','ILLEGIBLE','ADMINISTRATIVE_REPLACEMENT','OTHER') OR replacement_reason IS NULL)` — giá trị `replacement_reason` phải thuộc danh sách enum nếu có giá trị.
- `CHECK (adjustment_reason IN ('CORRECTION_PERSONAL_INFO','CORRECTION_ACADEMIC_INFO','CORRECTION_DIPLOMA_INFO','CORRECTION_ADMINISTRATIVE_ERROR','OTHER') OR adjustment_reason IS NULL)` — giá trị `adjustment_reason` phải thuộc danh sách enum nếu có giá trị.

---

## 3. Quản lý văn bằng — trạng thái và quy trình

### 3.1 Mô hình trạng thái (tách 4 nhóm độc lập)

Không dùng một trường `status` để đồng thời biểu diễn trạng thái xử lý, hiệu lực pháp lý và hành động điều chỉnh/cấp lại.

| Trường | Ý nghĩa | Các giá trị |
|--------|---------|-------------|
| `workflow_status` | Trạng thái xử lý hồ sơ | `draft`, `pending_approval`, `approved`, `issued` |
| `legal_status` | Hiệu lực pháp lý của văn bằng | `draft` (chưa phát hành), `valid` (hiệu lực), `revoked` (đã thu hồi) — `superseded` không được sử dụng trong quy trình hiện tại |
| `change_type` | Loại nghiệp vụ phát sinh bản ghi này | `none`, `initial_issue`, `adjustment`, `reissue`, `revocation` |
| `replacement_reason` | Nguyên nhân cấp lại/thay thế | `DAMAGED`, `LOST`, `ILLEGIBLE`, `ADMINISTRATIVE_REPLACEMENT`, `OTHER` |

### 3.2 Hai luồng phát hành văn bằng

**Luồng 1 – Admin cấp trực tiếp (không bắt buộc phê duyệt)**
- Admin có quyền tạo và cấp văn bằng trực tiếp. Không bắt buộc tạo bước `pending_approval`.
- `workflow_status` có thể chuyển `draft` → `issued` trong cùng một transaction (hoặc bỏ qua `pending_approval`/`approved` nếu Admin muốn).
- Hệ thống phải ghi nhận `created_by` (người tạo), `issued_by` (người thực hiện phát hành) và `issued_at` (thời điểm phát hành).
- Quyền cấp trực tiếp là toàn quyền của Admin; Admin có thể can thiệp/sửa/xóa văn bằng sau đó theo mục 5.3.

**Luồng 2 – Staff tạo hồ sơ, Admin phê duyệt**
- Staff có quyền tạo hồ sơ văn bằng (`workflow_status = draft`), sau đó gửi yêu cầu phê duyệt (chuyển sang `pending_approval`). Staff **không được** phát hành văn bằng trực tiếp.
- Người tạo yêu cầu và người phê duyệt phải là hai tài khoản khác nhau. Backend phải kiểm tra `created_by != approved_by` khi chuyển từ `pending_approval` sang `approved`.
- Nếu hai tài khoản giống nhau, từ chối thao tác và trả lỗi phù hợp.
- Phải ghi nhận `created_by` (người lập), `approved_by` (người phê duyệt), `approved_at` (thời điểm), và kết quả phê duyệt.
- Tách quyền: tạo hồ sơ / phê duyệt / phát hành là ba quyền riêng biệt.
- Không chỉ dựa vào việc ẩn/hiện nút trên frontend để bảo vệ quyền; backend phải kiểm tra lại mọi request.
- Không áp dụng quy tắc bắt buộc hai người phê duyệt đối với thao tác do Admin thực hiện, trừ khi người dùng cấu hình chính sách khác.

### 3.3 Quy trình vòng đời chi tiết

1. **Tạo nháp (`draft`):** Nhân viên nhập thông tin, chọn mẫu, chưa tạo mã số cuối cùng. `workflow_status = draft`, `legal_status = draft`, `change_type = none`. `diploma_number` và `issue_date` có thể NULL.

2. **Gửi duyệt (`pending_approval`):** (Bắt buộc đối với Staff tạo hồ sơ; không bắt buộc đối với Admin cấp trực tiếp) `workflow_status = pending_approval`, `legal_status = draft`.

3. **Phê duyệt (`approved`):** Người phê duyệt khác người lập kiểm tra điều kiện tốt nghiệp. `workflow_status = approved`, `legal_status = draft`. Ghi nhận `approved_by`, `approved_at`. Kiểm tra `created_by != approved_by`.

4. **Phát hành (`issued`):** `workflow_status = issued`, `legal_status = valid`, `change_type = initial_issue`. Sinh `diploma_number` theo định dạng `HV + DDMMYYYY + 6 chữ số ngẫu nhiên` (ví dụ `HV08122026001234`). Ngày cấp lấy theo múi giờ `Asia/Ho_Chi_Minh`. Xuất PDF on-demand. Ghi nhận `issued_by`, `issued_at`, `issue_date`.

   **Sinh mã văn bằng an toàn khi nhiều request đồng thời:**
   - Sinh phần ngày từ `issue_date` (định dạng DDMMYYYY, múi giờ Asia/Ho_Chi_Minh).
   - Sinh phần 6 chữ số ngẫu nhiên (bao gồm số 0 ở đầu, luôn đủ 6 chữ số).
   - Kiểm tra UNIQUE constraint trên `diploma_number` ở MySQL 8.4 LTS. Nếu phát sinh trùng mã, tự động tạo lại phần số ngẫu nhiên và kiểm tra lại.
   - Dùng transaction + `SELECT ... FOR UPDATE` hoặc retry với unique constraint để xử lý an toàn trường hợp nhiều người cấp văn bằng cùng lúc.

5. **Điều chỉnh (`adjusted`):** Khi cần sửa thông tin văn bằng đã phát hành → **tạo bản phát hành mới** (`change_type = adjustment`, `legal_status = valid`), giữ nguyên bản cũ. `replacement_of_diploma_id` phải là NULL (chỉ `reissue` mới gán trường này). Gán `original_diploma_id` copy từ bản cũ. Đồng thời gán `superseded_by_diploma_id` trên bản cũ trỏ về bản mới. Tạo bản ghi history. Không sửa trực tiếp nội dung của bản cũ (trừ khi Admin trực tiếp can thiệp theo mục 5.3). KHÔNG tự động áp dụng trạng thái thu hồi cho bản cũ.

6. **Thu hồi (`revoked`):** Cập nhật bản ghi hiện tại: `workflow_status` giữ nguyên `issued`, `legal_status = revoked`, `change_type = revocation` (cập nhật chỗ cũ, KHÔNG tạo bản diploma mới). Ghi lý do, người quyết định, thời điểm vào `diplomas_diplomahistory`. Không xóa vật lý (trừ khi Admin trực tiếp can thiệp theo mục 5.3).

7. **Cấp lại (`reissued`):** Tạo văn bằng mới (`change_type = reissue`), liên kết `replacement_of_diploma_id` về bản cũ, `original_diploma_id` copy từ bản cũ. Đồng thời gán `superseded_by_diploma_id` trên bản cũ trỏ về bản mới. **Bản cũ chuyển `legal_status = revoked`** (cố định). Tạo văn bằng mới với mã văn bằng mới theo định dạng `HV + DDMMYYYY + 6 chữ số`. Lưu lý do cấp lại (`replacement_reason`), người quyết định, thời điểm. Admin có thể xem toàn bộ lịch sử, văn bằng cũ, văn bằng mới và lý do thay đổi.

### 3.4 Quy tắc bảo toàn lịch sử (cập nhật theo quyết định Admin tuyệt đối)

- Mọi thay đổi quan trọng đối với văn bằng được ghi lịch sử trong `diplomas_diplomahistory`.
- Người thường: `diplomas_diplomahistory` chỉ cho phép INSERT, không cho UPDATE/DELETE qua API công khai.
- **Admin có quyền sửa và xóa** `diplomas_diplomahistory` và `audit_auditlog` theo mục 5.3.
- Khi Admin sửa/xóa dữ liệu lịch sử, hệ thống phải xử lý các quan hệ dữ liệu liên quan để tránh dữ liệu mồ côi hoặc lỗi tham chiếu (FK `ON DELETE SET NULL` trên `diploma_id` trong history; các FK tự tham chiếu `original_diploma_id`, `replacement_of_diploma_id`, `superseded_by_diploma_id` cũng dùng `ON DELETE SET NULL`). Sau khi Admin xóa văn bằng, các bản ghi liên kết tham chiếu đến văn bằng đó sẽ bị SET NULL, tra cứu công khai có thể trả về "không tìm thấy", và chuỗi liên kết văn bằng có thể bị gãy. Đây là hậu quả của quyền Admin tuyệt đối.
- **Giới hạn truy vết:** Khi Admin sửa hoặc xóa nhật ký, dữ liệu nhật ký trong hệ thống **có thể không còn phản ánh đầy đủ lịch sử trước đó**. Không có hệ thống lưu trữ nhật ký bên ngoài hoặc cơ chế chống can thiệp trừ khi chủ dự án phê duyệt.

---

## 4. Tra cứu công khai

### 4.1 Phương thức tra cứu chính

Tra cứu công khai bằng mã số văn bằng (`diploma_number`) là phương thức tra cứu chính của hệ thống. Định dạng mã số văn bằng: `HV + DDMMYYYY + 6 chữ số ngẫu nhiên` (ví dụ `HV08122026001234`).

Mã số văn bằng được lưu trong trường `diplomas_diploma.diploma_number`, có UNIQUE constraint khi có giá trị. Chỉ hiển thị trong tra cứu công khai khi `workflow_status = issued` và `legal_status = valid`.

### 4.2 Quy trình tra cứu công khai

1. Người dùng nhập `diploma_number` vào trang tra cứu công khai (không cần đăng nhập).
2. Backend tra cứu `diplomas_diploma` WHERE `diploma_number = ?`.
3. Kiểm tra:
   - Tồn tại?
   - Nếu `legal_status = revoked` **và** `superseded_by_diploma_id` không NULL → trả về "Đã thu hồi – đã cấp lại văn bằng mới" kèm số văn bằng hiện hành trong chuỗi liên kết (qua `superseded_by_diploma_id`), chỉ hiển thị sáu trường công khai của bản mới.
   - Nếu `legal_status = revoked` mà `superseded_by_diploma_id` IS NULL → trả về "Đã thu hồi".
   - `workflow_status = issued` và `legal_status = valid` và `superseded_by_diploma_id` IS NULL → trả về hợp lệ.
   - Nếu `superseded_by_diploma_id` không NULL (bản đã bị thay thế bằng bản điều chỉnh, chưa thu hồi) → trả về "Đã bị thay thế, xem bản mới" kèm số văn bằng hiện hành trong chuỗi liên kết (qua `superseded_by_diploma_id`).
   - `workflow_status = draft` hoặc `pending_approval` hoặc `approved` → trả về "Chưa cấp".
   - Không tìm thấy `diploma_number` → trả về "Không tìm thấy".
4. Chỉ trả về **sáu trường công khai**: Họ tên, Số văn bằng, Loại văn bằng, Ngày cấp, Trạng thái, Đơn vị cấp.
5. KHÔNG trả về: Ngày sinh, Số CCCD/CMND hoặc giấy tờ tùy thân, Địa chỉ, Số điện thoại, Email, Mã sinh viên nội bộ, Điểm số và kết quả học tập, Thông tin tài khoản hoặc dữ liệu nội bộ khác.
6. Toàn bộ nội dung tra cứu công khai hiển thị bằng tiếng Việt.

### 4.3 Giới hạn tần suất và bảo mật

- Rate limiting: tối đa 10 tra cứu/phút/IP cho endpoint công khai.
- Nếu vượt ngưỡng → trả HTTP 429.
- Có cơ chế chống dò tìm số văn bằng (rate limiting, không trả về thông tin chi tiết khi không tìm thấy).
- Không trả dữ liệu nội bộ trong API response thông thường.
- Có chính sách cache phù hợp, tránh cache kết quả tra cứu nhạy cảm.
- Toàn bộ nội dung tra cứu công khai hiển thị bằng tiếng Việt.

---

## 5. Xác thực và phân quyền (RBAC)

### 5.1 Chiến lược xác thực (chọn rõ một chiến lược chính)

**Chiến lược chính:** JWT Access Token + Refresh Token trong **HttpOnly Secure Cookie** (SameSite=Strict), triển khai cùng domain qua Nginx.

| Loại | Thời gian sống | Lưu trữ | Mục đích |
|------|---------------|---------|----------|
| Access Token | 15 phút | HttpOnly Secure Cookie | Gọi API |
| Refresh Token | 7 ngày | HttpOnly Secure Cookie (SameSite=Strict) | Làm mới access token |

- Không lưu token trong localStorage/sessionStorage để tránh XSS đánh cắp token.
- Refresh token rotation: mỗi lần refresh, phát hành refresh token mới, blacklist token cũ.
- Blacklist lưu trong Redis với TTL bằng thời gian sống còn lại của token cũ.
- Logout: xóa cookie, blacklist refresh token hiện tại.
- Phân biệt việc vô hiệu hóa refresh token (blacklist, immediate) với thời hạn còn hiệu lực của access token (15 phút, hết hạn tự động).
- Xử lý token bị tái sử dụng (reuse detection): nếu phát hiện refresh token đã bị dùng lại → revoke toàn bộ session của user.
- **Xử lý race condition refresh token rotation:** Khi nhiều request đồng thời sử dụng cùng một refresh token (ví dụ hai tab trình duyệt cùng gọi `/auth/refresh/`), hệ thống sử dụng cơ chế khoá/atomic operation trên refresh token family — chỉ cho phép một request xoay tròn thành công tại một thời điểm. Request kia nhận phản hồi 401 và bắt buộc đăng nhập lại. Việc blacklist token cũ và phát hành token mới phải thực hiện nguyên tử (atomic) trong cùng transaction để tránh hai request cùng nhận token mới hợp lệ. Khi phát hiện reuse → revoke toàn bộ refresh token family của user và ghi vào audit log.

### 5.2 CSRF, CORS, XSS

| Vấn đề | Biện pháp |
|--------|-----------|
| CSRF | Django CSRF middleware bật cho cookie-based auth. Next.js lấy CSRF token từ Django (cookie `csrftoken` hoặc endpoint chuyên dụng) và gửi kèm mỗi request `POST/PUT/PATCH/DELETE` (header `X-CSRFToken`). SameSite=Strict trên auth cookie. |
| CORS | Nginx/Django chỉ cho phép origin của frontend được phép (không `*`). |
| XSS | HttpOnly cookie, CSP header, sanitize input/output, Next.js tự động escape. Không dùng `dangerouslySetInnerHTML` trừ khi thực sự cần và đã sanitize. |

**Luồng Next.js gửi cookie và CSRF token đến Django:**

**Từ trình duyệt (client-side fetch):**
- Sử dụng `credentials: 'include'` để gửi cookie `access_token`, `refresh_token`, `csrftoken` cùng request.
- Đọc `csrftoken` từ cookie và gán vào header `X-CSRFToken` (hoặc trong body) cho các method ghi.

**Từ server-side (Next.js SSR / Route Handlers):**
- Lấy cookie từ request headers của người dùng, forward vào `fetch` lên Django (header `Cookie`).
- Đọc `csrftoken` từ cookie của request và gán vào header `X-CSRFToken` của request outbound.
- Nginx forward cookie (`proxy_set_header Cookie $http_cookie;`).

**Refresh flow:**
- Khi nhận 401, Next.js dùng `refresh_token` gọi `POST /auth/refresh/`, nhận access token mới + refresh token mới (cũ bị blacklist), thử lại request gốc.

### 5.3 Ma trận quyền (cập nhật theo quyết định Admin tuyệt đối)

| Vai trò | users | roles/permissions | students | courses | subjects | classes | enrollments | results | graduations | diplomas | diploma-history | audit-logs | verification-public | backups | Cấu hình hệ thống |
|---------|-------|-----------------|----------|---------|----------|---------|-------------|---------|-------------|----------|-----------------|------------|---------------------|---------|-------------------|
| **Admin** | full CRUD | full CRUD | full CRUD | full CRUD | full CRUD | full CRUD | full CRUD | full CRUD | full CRUD | **full CRUD (bao gồm issued)** | **full CRUD** | **full CRUD** | **full CRUD** | **full CRUD** | full (thay đổi quyền/chính sách) |
| **Staff** | view/add/change | KHÔNG | view/add/change | view | view | view | view/add/change | view | view | view/add (tạo draft), submit_for_approval | view | view | GET công khai | KHÔNG | KHÔNG |
| **Teacher** | KHÔNG | KHÔNG | view (lớp mình dạy) | view | view (môn mình dạy) | view (lớp mình dạy) | view (lớp mình dạy) | add/change (môn mình phụ trách) | view | view | view | KHÔNG | KHÔNG | KHÔNG | KHÔNG |
| **Student** | KHÔNG | KHÔNG | view (bản thân) | view | view | view | view (bản thân) | view (bản thân) | view (bản thân) | view (bản thân) | view (bản thân) | KHÔNG | GET công khai | KHÔNG | KHÔNG |
| **Public** | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | KHÔNG | GET (6 trường) | KHÔNG | KHÔNG |

**Quyền Admin tuyệt đối:**
- Admin có **toàn quyền CRUD** trên backend: xem, thêm, sửa, xóa dữ liệu của tất cả module.
- Admin có quyền **sửa và xóa văn bằng đã phát hành** (`workflow_status = issued`).
- Admin có quyền **sửa và xóa dữ liệu lịch sử điều chỉnh, cấp lại, thu hồi** (`diplomas_diplomahistory`).
- Admin có quyền **sửa và xóa lịch sử nghiệp vụ** và **nhật ký kiểm toán (Audit Logs)**. Audit Log **KHÔNG** bất biến.
- Admin quản lý tài khoản, vai trò, quyền hạn, cấu hình hệ thống.
- Admin thực hiện hoặc can thiệp vào quy trình nghiệp vụ mà không bị giới hạn bởi quyền của Staff/Teacher/Student.
- Admin có quyền **xuất backup** và **tải file backup** bất cứ lúc nào.
- Quyền Admin được **kiểm tra ở backend** (custom permission class, object-level), không chỉ ẩn/hiện nút trên frontend.
- Admin có thể thay đổi quyền và chính sách phân quyền (ví dụ bật/tắt yêu cầu hai người phê duyệt).
- Vai trò khác (Staff, Teacher, Student, Public) **không được tự nâng quyền** hoặc vượt qua kiểm tra quyền backend.
- Không áp dụng quy tắc bắt buộc hai người phê duyệt đối với thao tác do Admin thực hiện, trừ khi người dùng cấu hình chính sách khác.

**Quyền Staff:**
- Staff có quyền tạo hồ sơ văn bằng (`draft`) và gửi yêu cầu phê duyệt (`pending_approval`).
- Staff **KHÔNG** được phát hành văn bằng trực tiếp (`issue`), **KHÔNG** được duyệt/từ chối yêu cầu, **KHÔNG** được điều chỉnh/cấp lại/thu hồi văn bằng đã phát hành.
- Staff **KHÔNG** được xuất backup.

**Xử lý quan hệ khi Admin xóa dữ liệu liên kết:**

#### Soft Delete
Soft Delete là thao tác đánh dấu dữ liệu đã xóa (trường `is_deleted = true`, `deleted_at` có giá trị). Dữ liệu vẫn còn trong database, không hiển thị trong danh sách thông thường, không tự động làm mất các quan hệ FK. Cần quy định dữ liệu Soft Delete có được tra cứu công khai hay không (khuyến nghị: không tra cứu công khai).

Phân biệt 4 trạng thái dữ liệu:

| Trạng thái | Ý nghĩa | Dữ liệu trong DB | Hiển thị danh sách | Tra cứu công khai |
|------------|---------|------------------|--------------------|-------------------|
| `valid` | Văn bằng còn hiệu lực | `is_deleted=false`, `legal_status='valid'` | Có | Có (nếu `workflow_status=issued`) |
| `revoked` | Văn bằng đã bị thu hồi | `is_deleted=false`, `legal_status='revoked'` | Có (có thể gắn nhãn) | Có → trả "đã thu hồi" |
| Soft Deleted | Bản ghi được đánh dấu đã xóa | `is_deleted=true`, dữ liệu còn | Không | Không → trả "không tìm thấy" |
| Hard Deleted | Bản ghi bị xóa vật lý khỏi database | Bản ghi không còn | Không | Không → trả "không tìm thấy" |

**Không được đồng nhất Soft Delete với thu hồi văn bằng.** Thu hồi (`legal_status = revoked`) là thao tác nghiệp vụ; Soft Delete là thao tác quản trị xóa mềm.

#### Chính sách Foreign Key (ON DELETE) theo từng quan hệ

Admin vẫn có toàn quyền CRUD backend (xem mục 5.3 Quyền Admin tuyệt đối). RESTRICT là cơ chế bảo vệ tính toàn vẹn dữ liệu, không phải tước quyền Admin. Nếu muốn xóa bản ghi đang bị RESTRICT, Admin phải xử lý các bản ghi phụ thuộc theo trình tự phù hợp. KHÔNG tự động xóa lịch sử hoặc chuỗi văn bằng bằng CASCADE.

| # | Quan hệ | FK column | Nullable | ON DELETE | Lý do lựa chọn | Hậu quả khi Admin xóa đối tượng được tham chiếu | Cần lưu lịch sử bổ sung |
|---|---------|-----------|----------|-----------|----------------|--------------------------------------------------|------------------------|
| 1 | Văn bằng gốc → các bản điều chỉnh/cấp lại liên kết | `original_diploma_id` (self) | NULLABLE | **RESTRICT** | Bản gốc là mốc tham chiếu chuỗi phiên bản. Xóa gốc sẽ làm gãy chuỗi truy vết "bản này điều chỉnh/cấp lại từ bản nào". | Không cho xóa văn bằng gốc còn tồn tại bản tham chiếu. Admin phải xóa/thay đổi liên kết các bản mới trước, hoặc chuyển `original_diploma_id` về NULL (nếu cho phép) rồi mới xóa. | Có — ghi vào `diplomas_diplomahistory` khi thay đổi/xóa liên kết gốc. |
| 2 | Văn bằng cũ → văn bằng cấp lại liên kết | `replacement_of_diploma_id` (self) | NULLABLE | **RESTRICT** | Quan hệ chỉ dùng cho `reissue`, cần bảo toàn nguồn truy vết "bản này cấp lại từ bản cũ nào". | Không cho xóa bản cũ còn có bản mới trỏ về qua `replacement_of_diploma_id`. Phải xử lý bản mới trước. | Có — ghi lý do cấp lại vào history. |
| 3 | Văn bằng mới → các văn bằng cũ trỏ về | `superseded_by_diploma_id` (self) | NULLABLE | **RESTRICT** | Dùng duyệt xuôi từ bản cũ sang bản mới. Xóa bản mới sẽ làm mất thông tin "bản này được thay thế bởi bản nào". | Không cho xóa bản mới còn có bản cũ trỏ về. Phải cập nhật `superseded_by_diploma_id` trên các bản cũ về NULL trước. | Có — ghi vào history khi thay thế. |
| 4 | Văn bằng → lịch sử thay đổi | `diplomas_diplomahistory.diploma_id` | NULLABLE | **SET NULL** (soft delete) / **RESTRICT** (hard delete) | Lịch sử cần tồn tại độc lập để audit. Với soft delete, diploma không bị xóa vật lý nên history giữ liên kết. Nếu Admin hard delete diploma, history không bị mất mà gắn NULL. | Nếu soft delete: history giữ nguyên liên kết, dữ liệu còn truy vết được. Nếu hard delete: `diploma_id` → NULL, lịch sử vẫn còn nhưng không biết thuộc diploma nào (giảm giá trị truy vết). | Có — `diplomas_diplomahistory` bản thân là lịch sử bổ sung. |
| 5 | Văn bằng → học viên | `student_id` | NOT NULL | **RESTRICT** | Học viên là đối tượng cấp văn bằng, cột NOT NULL (mỗi văn bằng phải có học viên). Xóa học viên sẽ làm mất ngữ cảnh ownership của văn bằng. | Không cho xóa học viên còn tồn tại văn bằng liên kết. Phải xóa/chuyển văn bằng trước hoặc soft delete học viên (văn bằng vẫn hiển thị nhưng học viên bị ẩn). | Có — history ghi `student_id` khi cấp. |
| 6 | Văn bằng → loại văn bằng | `type_id` | NOT NULL | **RESTRICT** | Loại văn bằng là metadata bắt buộc, cột NOT NULL. | Không cho xóa loại văn bằng còn được dùng bởi ít nhất một văn bằng. | Có — history ghi `type_id`. |
| 7 | Văn bằng → mẫu văn bằng | `template_id` | NULLABLE | **SET NULL** (chọn lọc) | Mẫu là tùy chọn (có thể NULL). Nếu xóa mẫu, văn bằng vẫn cần giữ lại, chỉ mất thông tin in mẫu. | Văn bằng giữ nguyên, `template_id` → NULL. PDF xuất sau sẽ dùng mẫu hiện tại hoặc báo lỗi nếu không có mẫu. | Có — history snapshot `template_id` tại thời điểm cấp. |
| 8 | Văn bằng → quyết định tốt nghiệp | `graduation_id` | NULLABLE | **SET NULL** (chọn lọc) | Quyết định tốt nghiệp là tùy chọn (văn bằng có thể cấp ngoài quy trình tốt nghiệp thông thường). Cột NULLABLE. | Văn bằng giữ nguyên, `graduation_id` → NULL. Mất liên kết đến quyết định nhưng văn bằng vẫn hợp lệ. | Có — history ghi `graduation_id`. |
| 9 | Văn bằng → người thực hiện (`created_by`/`issued_by`/`approved_by`) | `created_by`, `issued_by`, `approved_by` (FK → `accounts_user`) | NULLABLE | **SET NULL** (chọn lọc) | Nhân viên thực hiện có thể rời hệ thống, nhưng văn bằng phải giữ bằng chứng "ai đã thực hiện". Cột NULLABLE. | Văn bằng giữ nguyên, trường người thực hiện → NULL. Mất biết người thao tác nhưng không làm hỏng văn bằng. | Có — `audit_auditlog` và `diplomas_diplomahistory` ghi `changed_by`/`decided_by`. |

**Tổng hợp chính sách ON DELETE:**  
RESTRICT: quan hệ 1, 2, 3, 5, 6.  
SET NULL (chọn lọc, chỉ cột NULLABLE): quan hệ 4, 7, 8, 9.  
CASCADE: KHÔNG dùng.

**Rủi ro khi Admin xóa:**
- Nếu Admin xóa văn bằng đã phát hành (`issued`) (hard delete), tra cứu công khai sẽ trả về "không tìm thấy". Đây là rủi ro pháp lý cần chủ dự án nhận thức.
- Sau hard delete, các FK `ON DELETE SET NULL` (quan hệ 4, 7, 8, 9) sẽ gỡ liên kết (các bản liên kết giữ nguyên nhưng `..._id` → NULL). Các quan hệ RESTRICT (1, 2, 3, 5, 6) sẽ chặn xóa nếu còn bản tham chiếu.
- Với Soft Delete, dữ liệu vẫn còn trong DB, các liên kết FK vẫn hoạt động, chỉ không hiển thị trong danh sách thông thường.
- Khi Admin chủ động xóa lịch sử (`diplomas_diplomahistory`), dữ liệu lịch sử có thể bị mất; nếu hard delete thì `diploma_id` → NULL, lịch sử vẫn còn nhưng mất liên kết với văn bằng.

#### 5.3.1 Quyền API theo phương thức HTTP và nghiệp vụ

Ma trận quyền tại mục 5.3 thể hiện cấp độ truy cập theo module. Chi tiết quyền theo từng phương thức HTTP (GET, POST, PUT/PATCH, DELETE) và nghiệp vụ cụ thể được liệt kê tại mục 6.5 (Danh sách API chính). Các quy tắc chuẩn hóa sau áp dụng cho tất cả endpoint:

| Phương thức HTTP | Hành động nghiệp vụ | Quyền yêu cầu |
|-----------------|---------------------|---------------|
| GET | Xem tra cứu công khai | Public (không cần auth, rate-limited) |
| GET | Xem danh sách chi tiết | Authenticated, object-level permission |
| POST | Tạo bản ghi mới | Authenticated, role-based permission (ví dụ: Staff tạo draft, Admin phát hành) |
| PUT/PATCH | Sửa bản ghi | Authenticated, object-level permission; Admin tuyệt đối cho văn bằng issued |
| DELETE | Xóa bản ghi | Authenticated, object-level permission; Admin tuyệt đối; RESTRICT nếu có dữ liệu liên kết |

**Quy tắc chung:**
- Public chỉ được GET endpoint tra cứu công khai (`/public/verify/diploma/{number}/`).
- Tất cả endpoint khác yêu cầu xác thực (Access Token trong HttpOnly Secure Cookie).
- Sửa/xóa văn bằng issued chỉ Admin tuyệt đối.
- Tạo/văn bằng (issue) chỉ Admin.
- Staff chỉ được tạo draft và gửi duyệt (submit-for-approval), không được phát hành trực tiếp.
- Xóa dữ liệu có liên kết (học viên, loại văn bằng) bị RESTRICT nếu còn văn bằng liên kết.


- `accounts_user`: dùng để đăng nhập, phân quyền hệ thống.
- `students_student`: hồ sơ học nghiệp vụ (mã học viên, điểm, lớp).
- Liên kết qua `students_student.user_id` (nullable, unique).

### 5.5 Nhật ký

- Mọi thao tác quan trọng được ghi vào `audit_auditlog` (bao gồm thao tác của Admin, bao gồm soft delete / hard delete).
- Ghi: user thực hiện, action, entity_type, entity_id, old_values, new_values, IP, thời gian.
- Không ghi password, access token, refresh token vào log.
- Hạn chế dữ liệu cá nhân không cần thiết.
- **Retention:** Lưu giữ tối đa 6 tháng. Hệ thống tự động xóa các bản ghi Audit Log quá 6 tháng (qua Celery task định kỳ).
- Phân biệt rõ: `diplomas_diplomahistory` (lịch sử thay đổi văn bằng), `audit_auditlog` (nhật ký hoạt động hệ thống), và các nhật ký nghiệp vụ khác.

### 5.6 Khởi tạo Admin đầu tiên và quản lý mật khẩu

#### 5.6.1 Tài khoản Admin bootstrap

Hệ thống phải có cơ chế bootstrap để tạo tài khoản Admin đầu tiên khi hệ thống chưa có Admin nào:

- Username mặc định: `admin`
- Mật khẩu khởi tạo: `123123` (chỉ là mật khẩu tạm thời, không phải mật khẩu sử dụng lâu dài)
- Vai trò: Admin
- Quyền hạn: Toàn quyền quản trị hệ thống
- Cơ chế tạo: Chỉ tạo tài khoản bootstrap khi hệ thống **chưa có Admin**. Không tự động tạo thêm tài khoản Admin bootstrap trong những lần khởi động sau.
- Mã hóa mật khẩu: Sử dụng cơ chế password hashing an toàn của Django (Argon2id). Tuyệt đối không lưu mật khẩu dạng văn bản thuần.
- Không ghi mật khẩu vào application log, Docker log hoặc Git repository.

#### 5.6.2 Bắt buộc đổi mật khẩu lần đầu

- Tài khoản Admin phải **bắt buộc đổi mật khẩu** ngay lần đăng nhập đầu tiên.
- Nếu chưa đổi mật khẩu khởi tạo `123123`, Admin chỉ được phép thực hiện các thao tác cần thiết để đổi mật khẩu; không được sử dụng các chức năng quản trị thông thường.
- Sau khi đổi mật khẩu thành công, trạng thái bắt buộc đổi mật khẩu phải được gỡ bỏ.
- Mật khẩu khởi tạo `123123` không được đưa vào tài liệu triển khai công khai hoặc ví dụ cấu hình production.

#### 5.6.3 Quy trình đổi và đặt lại mật khẩu

**Đổi mật khẩu khi người dùng còn đăng nhập:**
- Người dùng đã đăng nhập có thể đổi mật khẩu của chính mình qua giao diện quản lý tài khoản.
- Yêu cầu nhập mật khẩu hiện tại và mật khẩu mới.
- Sau khi đổi thành công, tất cả session khác của người dùng bị vô hiệu hóa (refresh token family bị revoke).

**Admin đặt lại mật khẩu cho Staff:**
- Admin có quyền đặt lại mật khẩu cho bất kỳ tài khoản Staff nào.
- Quá trình này không yêu cầu email (SMTP không bắt buộc trong M1).
- Admin đặt mật khẩu mới tạm thời, Staff phải đổi mật khẩu này ngay lần đăng nhập đầu tiên.

**Khôi phục tài khoản Admin khi mất quyền truy cập:**
- Nếu Admin quên mật khẩu và không còn đăng nhập được, cần quy trình khôi phục được Project Owner xác nhận.
- Trong M1, không có chức năng gửi email đặt lại mật khẩu (SMTP không cấu hình).
- Các phương án đang được xem xét:
  - Phương án A: Admin khác (nếu có) đặt lại mật khẩu cho Admin bị mất quyền truy cập.
  - Phương án B: Can thiệp trực tiếp vào database bằng script quản trị (không qua API).
  - Phương án C: Cấu hình SMTP và gửi link đặt lại mật khẩu qua email (giai đoạn M2/M3).
- **Trạng thái:** WAITING FOR PROJECT OWNER — cần quyết định chính sách khôi phục Admin khi mất mật khẩu.

### 5.7 Khôi phục Admin qua phpMyAdmin (yêu cầu của Project Owner)

**Bối cảnh:** Nhà cung cấp phần mềm cần có thể khôi phục quyền truy cập Admin cho khách hàng khi khách hàng quên mật khẩu Admin. Nhà cung cấp truy cập phpMyAdmin trên VPS, sao chép Django password hash đã chuẩn bị từ nguồn local hoặc kho lưu trữ nội bộ và cập nhật vào trường `password` của đúng tài khoản Admin trên VPS.

**Yêu cầu thiết kế:**

1. **Hash hợp lệ:** Hash phải là Django encoded password hợp lệ, tương thích Argon2id và cấu hình `PASSWORD_HASHERS` trên VPS. Hash phải được tạo bằng Django (có salt và định dạng đầy đủ). Không tự tạo hash bằng SQL hoặc thuật toán tùy ý.
2. **Phân biệt quy trình:**
   - **Bootstrap Admin:** Tạo tài khoản Admin đầu tiên khi hệ thống chưa có Admin (xem mục 5.6.1).
   - **Khôi phục mật khẩu bằng password hash:** Cập nhật trường `password` của Admin qua phpMyAdmin (xem mục 5.7).
   - **Đổi mật khẩu thông thường:** Người dùng đã đăng nhập đổi mật khẩu của chính mình (xem mục 5.6.3).
   - **Thu hồi session/token:** Sau khi khôi phục, phải thu hồi session/token cũ theo kiến trúc xác thực.
3. **Giới hạn thao tác:** Chỉ cập nhật trường `password` của đúng Admin account. Không thay toàn bộ user record. Không sửa username, user ID, role, profile hoặc dữ liệu nghiệp vụ.
4. **Sau khi khôi phục:**
   - Thu hồi session/token cũ theo kiến trúc xác thực.
   - Ghi Audit Log về hành động recovery (không ghi password hoặc hash vào Audit Log).
   - Bắt buộc khách hàng đổi mật khẩu mới sau khi đăng nhập.
   - Không tự tạo Admin thứ hai.
   - Không thay đổi quyền Admin.
5. **Quy trình Direct Database Edit:** Thao tác sửa trực tiếp database không tự chạy Django password-change hooks, không tự thu hồi session và không tự ghi Audit Log. Cần quy định xử lý bổ sung an toàn:
   - Sau khi cập nhật hash qua phpMyAdmin, nhà cung cấp phải thông báo khách hàng đăng nhập và đổi mật khẩu ngay.
   - Nhà cung cấp phải thực hiện thu hồi session/token riêng biệt (qua Django management command hoặc API).
   - Nhà cung cấp phải ghi Audit Log riêng biệt cho hành động recovery.
6. **Hướng dẫn vận hành phpMyAdmin:**
   - Xác định đúng database (theo Django `DATABASES` setting).
   - Xác định đúng bảng user thực tế theo Django `AUTH_USER_MODEL` (không mặc định là `auth_user` nếu dự án dùng custom user model).
   - Xác định đúng tài khoản Admin bằng `username = 'admin'` và ID.
   - Sao lưu giá trị `password` hiện tại trước khi cập nhật.
   - Cập nhật duy nhất trường `password`.
   - Kiểm tra đăng nhập với mật khẩu tương ứng với hash mới.
   - Thu hồi session/token.
   - Yêu cầu đổi mật khẩu sau recovery.
7. **Bảo mật hash khôi phục:** Hash khôi phục là credential có khả năng truy cập tài khoản Admin. Không đưa hash thật vào tài liệu public, Git hoặc source code. Tài liệu chỉ mô tả vị trí lưu trữ bảo mật nội bộ của nhà cung cấp và quy trình sử dụng.
8. **Cảnh bảo mật:** Hash khôi phục dùng chung cho nhiều khách hàng tạo ra shared recovery credential. Nếu một bên bị lộ, nhiều hệ thống có thể bị ảnh hưởng. Phải ghi rõ rủi ro và đề xuất bảo vệ kho hash. Không tự ý biến cơ chế này thành API công khai.
9. **Không dùng SMTP, secret questions hoặc Emergency Recovery Code:** Quy trình khôi復 Admin qua SSH management command vẫn được giữ như phương án vận hành khác, không được nhầm lẫn với phương thức phpMyAdmin mới.
10. **Local vs VPS:** Đổi mật khẩu trên local không tự động cập nhật VPS. Chỉ khi nhà cung cấp sao chép hash mới lên VPS thì VPS mới xác thực được mật khẩu tương ứng.

#### 5.7.1 Phương án A — Khôi phục qua phpMyAdmin

Phải mô tả rõ hai tình huống.

**Tình huống 1: Chuyển toàn bộ database Local lên VPS**

- Password hash của tài khoản Admin nằm trong database.
- Khi import toàn bộ database Local lên VPS, thông tin xác thực Admin được chuyển theo.
- Không cần đặt lại mật khẩu chỉ vì chuyển Local lên VPS.
- Người quản trị sử dụng mật khẩu hiện tại để đăng nhập.
- Nếu không nhớ mật khẩu, sử dụng phương án khôi phục qua phpMyAdmin hoặc SSH bên dưới.

**Tình huống 2: Chỉ cần khôi phục thông tin xác thực Admin từ database Local**

Có thể sử dụng phpMyAdmin để sao chép password hash của tài khoản Admin từ database Local sang bản ghi tài khoản Admin tương ứng trên VPS.

Yêu cầu kỹ thuật:

- Xác định đúng bảng và bản ghi tài khoản Admin theo cấu trúc Django Authentication thực tế.
- Kiểm tra username và định danh tài khoản để tránh cập nhật nhầm người dùng.
- Password hash phải được giữ nguyên, không chỉnh sửa hoặc giải mã.
- Chỉ thực hiện khi database và hệ thống xác thực tương thích.
- Sau khi sao chép, kiểm tra khả năng đăng nhập.
- Không sao chép mật khẩu dạng văn bản thuần.
- Không đưa password hash thật vào tài liệu, Git hoặc báo cáo.
- Không sử dụng hash dùng chung cho nhiều trường hoặc nhiều hệ thống.

Nếu chỉ sao chép password hash, đây là thao tác chuyển thông tin xác thực, không phải đọc lại mật khẩu cũ.

**Cảnh báo bắt buộc khi sao chép password hash qua phpMyAdmin:**

- Sao chép password hash từ Local sang VPS có thể **ghi đè mật khẩu hiện tại** của tài khoản Admin trên VPS.
- Phải xác định chính xác tài khoản đích trước khi ghi đè thông tin xác thực.
- Phải xác nhận trước khi thực hiện thao tác ghi đè.
- Chỉ thực hiện khi hệ thống xác thực trên VPS tương thích với database Local.
- Sau khi cập nhật, phải kiểm tra đăng nhập và xác nhận quyền Admin của tài khoản đó.
- Không công khai hash hoặc mật khẩu trong báo cáo, tài liệu public, Git hoặc source code.

#### 5.7.2 Phương án B — Đặt lại mật khẩu Admin qua SSH

Nguyên tắc:

- Người có quyền SSH hợp lệ truy cập máy chủ VPS.
- Truy cập môi trường chạy Django Backend.
- Sử dụng Django management command chính thức để đặt lại mật khẩu cho tài khoản Admin hiện có.
- Ưu tiên lệnh `python manage.py changepassword admin` khi username thực tế là `admin`.
- Nếu chạy Django trong Docker, thực hiện lệnh bên trong container Backend đang chạy; phải xác định đúng service/container name từ cấu hình thực tế, không tự đoán tên.
- Nhập mật khẩu mới theo yêu cầu tương tác của Django.
- Kiểm tra đăng nhập bằng mật khẩu mới.
- Yêu cầu sử dụng mật khẩu đủ mạnh.
- Ghi nhận hoạt động khôi phục theo khả năng Audit Log hiện có.

**Lưu ý bảo mật bắt buộc:**

- Django lưu password hash, không lưu mật khẩu gốc để đọc ngược.
- Không có cách hợp lệ để lấy lại mật khẩu cũ dạng văn bản từ password hash.
- SSH được dùng để đặt lại mật khẩu mới, không phải giải mã mật khẩu cũ.
- Không truyền mật khẩu trực tiếp trong command line, script, log hoặc tài liệu.
- Không ghi mật khẩu mới vào Git hoặc báo cáo.
- Không tạo tài khoản Admin mới nếu tài khoản Admin hiện tại vẫn tồn tại.
- Không xóa hoặc thay thế bản ghi Admin chỉ để khôi phục mật khẩu.
- Phải kiểm tra đúng tài khoản trước khi đặt lại mật khẩu.
- Sau khi khôi phục, cần kiểm tra trạng thái tài khoản, quyền Admin và khả năng đăng nhập.
- Không tự ý bỏ qua cơ chế đổi mật khẩu lần đầu hoặc các chính sách bảo mật đã được phê duyệt.

**So sánh hai phương án:**

| Tiêu chí | phpMyAdmin | SSH |
|----------|------------|-----|
| Cách thực hiện | Sao chép password hash | Đặt mật khẩu mới bằng Django command |
| Có lấy lại mật khẩu cũ dạng văn bản không? | Không | Không |
| Có thể giữ mật khẩu hiện tại không? | Có, nếu hash tương thích | Không, vì đặt mật khẩu mới |
| Cần truy cập | Database | Máy chủ và môi trường Django |
| Phù hợp | Chuyển hash từ Local sang VPS | Quên mật khẩu, cần đặt lại trực tiếp trên VPS |

Không tạo cơ chế khôi phục mới ngoài hai phương án trên nếu chưa được chủ dự án phê duyệt.

---

## 6. Thiết kế API (REST)

### 6.1 Quy tắc đặt tên endpoint

- Base: `https://thanhcomputer.zapto.org/api/v1/`
- Endpoint dùng danh từ số nhiều, chữ thường, dấu gạch ngang nếu cần.
- Hành động đặc biệt dùng POST đến sub-resource: `/api/v1/diplomas/{id}/revoke/`
- Tra cứu công khai tách riêng: `/api/v1/public/verify/`

### 6.2 Định dạng request/response

**Thành công:**
```json
{
  "success": true,
  "data": { ... },
  "message": "Tùy chọn"
}
```

**Lỗi:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Dữ liệu không hợp lệ",
    "details": { "email": ["Email đã tồn tại"] }
  }
}
```

### 6.3 Phân trang

`?page=1&page_size=20` (có `max_page_size` giới hạn để tránh abuse)

Phản hồi:
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

### 6.4 Lọc và tìm kiếm

- Lọc chính xác: `?status=issued&type_id=5`
- Tìm kiếm văn bản: `?search=Nguyen Van A`
- Sắp xếp: `?ordering=-created_at`

### 6.5 Danh sách API chính

#### Auth (`/auth/me/` PHẢI yêu cầu xác thực)
| Method | Endpoint | Mô tả | Quyền |
|--------|----------|-------|-------|
| POST | `/auth/login/` | Đăng nhập, set cookie access + refresh | Public |
| POST | `/auth/refresh/` | Làm mới access token | Public (cần refresh token hợp lệ) |
| POST | `/auth/logout/` | Xóa cookie, blacklist refresh | Authenticated |
| GET | `/auth/me/` | Thông tin user hiện tại | **Authenticated (bắt buộc)** |

#### Danh mục & Đào tạo (cần auth, phân quyền)
| Method | Endpoint | Quyền |
|--------|----------|-------|
| GET/POST/PATCH/DELETE | `/users/`, `/users/{id}/` | Admin (Staff theo quyền cấp) |
| GET/POST/PATCH/DELETE | `/roles/`, `/permissions/` | Admin |
| GET/POST/PATCH/DELETE | `/students/`, `/students/{id}/` | Authenticated (object-level: student chỉ bản thân) |
| GET/POST/PATCH/DELETE | `/courses/`, `/courses/{id}/` | Authenticated |
| GET/POST/PATCH/DELETE | `/subjects/`, `/subjects/{id}/` | Authenticated |
| GET/POST/PATCH/DELETE | `/classes/`, `/classes/{id}/` | Authenticated (Teacher: lớp mình dạy) |
| GET/POST/PATCH/DELETE | `/enrollments/`, `/enrollments/{id}/` | Authenticated (object-level) |
| GET/POST/PATCH/DELETE | `/results/`, `/results/{id}/` | Authenticated (Teacher: môn mình dạy; Student: bản thân) |
| GET/POST/PATCH/DELETE | `/graduations/`, `/graduations/{id}/` | Authenticated |
| GET/POST/PATCH/DELETE | `/diploma-types/`, `/diploma-templates/` | Authenticated |

#### Văn bằng
| Method | Endpoint | Quyền |
|--------|----------|-------|
| GET/POST/PATCH/DELETE | `/diplomas/`, `/diplomas/{id}/` | Authenticated (object-level) |
| PATCH/DELETE | `/diplomas/{id}/` | **Sửa/xóa văn bằng (bao gồm issued)** | **Admin tuyệt đối** |
| POST | `/diplomas/{id}/issue/` | Phát hành văn bằng | Admin |
| POST | `/diplomas/{id}/submit-for-approval/` | Staff gửi yêu cầu phê duyệt (draft → pending_approval) | Staff |
| POST | `/diplomas/{id}/approve/` | Admin duyệt yêu cầu (pending_approval → approved, kiểm tra created_by != approved_by) | Admin |
| POST | `/diplomas/{id}/reject/` | Admin từ chối yêu cầu (pending_approval → draft, bắt buộc lý do) | Admin |
| POST | `/diplomas/{id}/adjust/` | Điều chỉnh → tạo bản mới (replacement_of_diploma_id = NULL, bắt buộc `adjustment_reason`) | **Admin tuyệt đối** |
| POST | `/diplomas/{id}/revoke/` | Thu hồi văn bằng | **Admin tuyệt đối** |
| POST | `/diplomas/{id}/reissue/` | Cấp lại văn bằng (bản cũ → revoked, tạo bản mới, bắt buộc `replacement_reason`) | **Admin tuyệt đối** |
| GET | `/diplomas/{id}/pdf/` | Xuất PDF on-demand (backend trả PDF trực tiếp, không lưu file) | Authenticated |
| GET | `/diplomas/{id}/history/` | Lịch sử thay đổi văn bằng | Authenticated |
| GET/POST/PATCH/DELETE | `/diploma-history/`, `/diploma-history/{id}/` | Lịch sử nghiệp vụ văn bằng | **Admin full CRUD**; người thường chỉ view/INSERT |

#### Backup (chỉ Admin)
| Method | Endpoint | Quyền |
|--------|----------|-------|
| GET | `/backups/` | Danh sách backup (thời điểm, dung lượng, trạng thái) | Admin |
| POST | `/backups/trigger/` | Tạo backup ngay lập tức | Admin |
| GET | `/backups/{id}/download/` | Tải file backup về máy | Admin |
| GET | `/backups/{id}/status/` | Kiểm tra trạng thái task tạo backup | Admin |

#### Nhật ký hệ thống
| Method | Endpoint | Quyền |
|--------|----------|-------|
| GET/POST/PATCH/DELETE | `/audit-logs/`, `/audit-logs/{id}/` | Nhật ký hoạt động hệ thống | **Admin full CRUD** |

#### Tra cứu công khai (không cần auth, rate limited, chỉ 6 trường)
| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/public/verify/diploma/{diploma_number}/` | Tra cứu theo số văn bằng (định dạng `HV + DDMMYYYY + 6 chữ số`) |

---

## 7. Bảo mật

### 7.1 Đăng nhập và quản lý phiên

- JWT Access Token (15 phút) + Refresh Token (7 ngày) trong HttpOnly Secure Cookie.
- Refresh token rotation + blacklist khi logout. Blacklist TTL = thời gian sống còn lại của token.
- Mật khẩu băm bằng Argon2id.
- Giới hạn đăng nhập sai: 5 lần → khóa tạm 15 phút (counter lưu trong Redis/DB, reset sau khung thời gian).
- Không ghi mật khẩu hoặc token vào log.
- Không hardcode mật khẩu, API key hoặc secret.

### 7.2 Bảo vệ API

- Input validation bằng Django serializers.
- Parameterized queries (ORM) → phòng SQL injection.
- Rate limiting qua django-ratelimit hoặc Nginx (đặc biệt endpoint tra cứu công khai).
- Kiểm tra quyền truy cập ở backend, không chỉ ở frontend (object-level permission).
- CORS chỉ cho domain frontend được phép.

### 7.3 Bảo mật tra cứu công khai

- Endpoint tra cứu công khai không yêu cầu xác thực, chỉ rate-limited.
- Chỉ trả về sáu trường công khai: Họ tên, Số văn bằng, Loại văn bằng, Ngày cấp, Trạng thái, Đơn vị cấp.
- KHÔNG trả về dữ liệu nội bộ (ngày sinh, CCCD, địa chỉ, điện thoại, email, mã sinh viên, điểm số, thông tin tài khoản).
- Rate limiting: tối đa 10 tra cứu/phút/IP.
- Không cache kết quả tra cứu nhạy cảm.
- Toàn bộ nội dung tra cứu công khai hiển thị bằng tiếng Việt.

### 7.4 Nhật ký

- Lưu lịch sử các thao tác quan trọng đối với văn bằng.
- Không cho phép sửa hoặc xóa âm thầm lịch sử văn bằng đã phát hành (trừ Admin theo mục 5.3).
- Không ghi password, access token, refresh token vào log.
- Audit Log lưu giữ tối đa 6 tháng, tự động xóa bản ghi quá hạn. Admin có quyền xem, sửa, xóa Audit Log bất cứ lúc nào. Audit Log **KHÔNG** bất biến.

### 7.5 File PDF và lưu trữ

- PDF văn bằng **KHÔNG được công khai trực tiếp** qua thư mục static/media.
- **Xuất PDF on-demand:** Khi người dùng nhấn nút "Xuất PDF" trên giao diện, Backend lấy dữ liệu văn bằng từ MySQL 8.4 LTS, tạo PDF theo mẫu văn bằng, và trả file PDF trực tiếp cho trình duyệt để hiển thị hoặc tải xuống.
- **KHÔNG lưu file PDF lâu dài** trên VPS, Docker Volume, S3 hay MinIO. Không tạo và lưu sẵn hàng loạt PDF. Không giữ lại file PDF gốc sau khi trả kết quả cho người dùng.
- **Quyết định Phương án B (PDF):** Khi xuất PDF, hệ thống luôn truy vấn dữ liệu hiện tại từ MySQL 8.4 LTS, không sử dụng snapshot dữ liệu học viên tại thời điểm cấp văn bằng. Thông tin định danh và nghiệp vụ của văn bằng (số hiệu, loại văn bằng, ngày cấp, đơn vị cấp) phải lấy từ đúng bản ghi văn bằng được yêu cầu xuất. Thông tin học viên (họ tên, v.v.) lấy từ dữ liệu hiện tại tại thời điểm xuất.
- MySQL 8.4 LTS lưu đủ dữ liệu của từng lần cấp phát (thông tin người được cấp, loại văn bằng, số hiệu, ngày cấp, đơn vị cấp, nội dung cần in, thông tin mẫu hoặc phiên bản mẫu cần thiết) trong `diplomas_diploma` và `diplomas_diplomahistory`.
- **Hệ quả:** PDF xuất lại không đảm bảo giống tuyệt đối PDF đã xuất trong quá khứ nếu dữ liệu nguồn (thông tin học viên) hoặc mẫu văn bằng đã thay đổi.
- Khi xuất lại văn bằng cũ, hệ thống lấy thông tin định danh và nghiệp vụ từ đúng bản ghi văn bằng đó, không lấy nhầm thông tin của văn bằng khác.
- **Mẫu văn bằng:** Khi xuất lại PDF, hệ thống sử dụng mẫu văn bằng (`template_id`) gán trên bản ghi diploma tại thời điểm xuất. Nếu mẫu văn bằng đã được sửa hoặc xóa sau khi cấp, PDF mới sẽ dùng mẫu hiện tại. Frontend phải hiển thị cảnh báo rõ ràng trước khi xuất PDF: *"PDF được tạo từ dữ liệu hiện tại. Nếu thông tin học viên hoặc mẫu văn bằng đã thay đổi, PDF mới có thể khác với bản PDF đã xuất trước đó."*
- Truy cập PDF qua Django view có xác thực (chỉ người có quyền xem văn bằng mới được tải PDF).

### 7.6 Backup và phục hồi dữ liệu

**Backup tự động:**
- Chạy tự động một lần mỗi ngày vào cuối ngày, theo múi giờ `Asia/Ho_Chi_Minh`.
- Lưu file backup trên VPS.
- Quản lý vòng đời 180 bản backup (tương ứng 180 ngày). Khi tạo bản backup thứ 181, chỉ xóa bản backup cũ nhất sau khi bản backup mới đã tạo thành công và được kiểm tra tính toàn vẹn.
- Backup bao gồm: MySQL 8.4 LTS (mysqldump), file tài sản được tải lên và sử dụng lâu dài (hình ảnh, logo, banner, tài nguyên mẫu văn bằng), file cấu hình triển khai cần thiết để khôi phục hệ thống (ví dụ `.env`, cấu hình Nginx, Docker Compose), và các thư mục persistent khác mà ứng dụng cần để hoạt động. Logo và banner là persistent media, phải được backup, restore và migration cùng installation. **Không bao gồm file PDF** vì hệ thống không lưu PDF lâu dài (PDF được tạo on-demand).
- Không tự động cấu hình dịch vụ Offsite Backup. Không tự ý thêm dịch vụ lưu trữ trả phí.

**Backup thủ công qua Backend:**
- Bổ sung chức năng quản lý backup trong khu vực Admin.
- Admin có thể yêu cầu tạo backup ngay lập tức (endpoint `POST /backups/trigger/`).
- Admin có thể xuất/tải file backup về máy tính bất cứ lúc nào (endpoint `GET /backups/{id}/download/`).
- Hiển thị thời điểm tạo, dung lượng, trạng thái và kết quả backup.
- Chỉ Admin được phép thực hiện thao tác này ( Staff/Teacher/Student/Public nhận HTTP 403).
- Không cho phép người dùng không có quyền truy cập hoặc tải backup.
- Nginx **KHÔNG** phục vụ trực tiếp thư mục Backup công khai. Tải backup chỉ qua Django view có xác thực.
- Backend chỉ cho phép tải bản Backup đã hoàn thành và được kiểm tra tính toàn vẹn.
- Không lộ đường dẫn hệ thống hoặc thông tin nhạy cảm khi tải Backup.
- Tác vụ Backup thủ công cần có trạng thái xử lý rõ ràng (pending/completed/failed).

**An toàn dữ liệu:**
- Backup phải bao gồm MySQL 8.4 LTS, các dữ liệu cần thiết để phục hồi hệ thống, và các file cấu hình cần thiết để khôi phục hệ thống (ví dụ `.env`, cấu hình Nginx, Docker Compose). **Không bao gồm file PDF** vì hệ thống không lưu PDF lâu dài (PDF được tạo on-demand).
- **Mã hóa backup:** Tất cả file backup (database, persistent media, secrets) phải được mã hóa bằng AES-256-GCM hoặc giải pháp tương đương có authenticated encryption.
- **Quản lý khóa:** Khóa mã hóa backup phải được quản lý độc lập với file archive backup. Không lưu khóa mã hóa trong Git, source code, hoặc cùng archive backup. Khóa phải được lưu trữ ở vị trí bảo mật riêng biệt (ví dụ: file `.env` ngoài thư mục public, hoặc secret store riêng).
- **Quy trình khóa:** Bổ sung quy trình cấp quyền lấy khóa, mã hóa, giải mã và restore. Chỉ người được phân quyền mới có quyền truy cập khóa mã hóa.
- **Kiểm tra toàn vẹn sau giải mã:** Sau khi giải mã backup, phải kiểm tra tính toàn vẹn của dữ liệu trước khi restore.
- Có quy trình kiểm tra tính toàn vẹn của file backup sau mỗi lần tạo (tự động và thủ công).
- Có hướng dẫn phục hồi dữ liệu từ file backup trên VPS.
- Mỗi bản backup có trạng thái xử lý rõ ràng: pending (đang tạo), completed (đã tạo và kiểm tra toàn vẹn), failed (tạo thất bại).
- Không xóa backup cũ nếu bản backup mới chưa tạo thành công và kiểm tra tính toàn vẹn.
- Không thực hiện thao tác ghi đè hoặc xóa dữ liệu backup hàng loạt ngoài quy tắc đã duyệt.
- Không tự ý bổ sung dịch vụ lưu trữ trả phí hoặc dịch vụ quản lý khóa bên ngoài. Nếu cần đề xuất bản sao ngoài VPS, hãy ghi thành đề xuất riêng để chủ dự án quyết định.

### 7.7 Quản lý secret

- `.env` cho biến môi trường (SECRET_KEY, DB_PASSWORD, JWT_SECRET).
- Không ghi secret key vào application log.
- Không trả secret key về frontend.
- Không lưu secret key dạng văn bản thuần trong database.
- Trên VPS dùng file `.env` ngoài thư mục public hoặc Docker secrets.
- Không commit secret vào Git.

### 7.8 Cấu hình hệ thống

| Mục | Giá trị |
|-----|---------|
| Domain | `https://thanhcomputer.zapto.org/` (giá trị ví dụ cho installation development; mỗi installation production có domain riêng theo mục 7.9.5) |
| Timezone server | `Asia/Ho_Chi_Minh` (UTC+7) |
| Ngôn ngữ hệ thống | Tiếng Việt duy nhất (không i18n) |
| Multi-tenancy | KHÔNG (không chia sẻ database giữa các trường; hỗ trợ nhiều installation độc lập, mỗi installation một trường, database riêng, cấu hình riêng, persistent media riêng — xem mục 7.9.1) |

**SMTP và Email (M1):**
- M1 không bắt buộc cấu hình SMTP. Hệ thống vẫn hoạt động bình thường khi SMTP chưa cấu hình.
- Thiết kế module gửi email có thể bật/tắt qua cấu hình (cờ `EMAIL_ENABLED`, mặc định `false` trong M1).
- SMTP provider và credential lấy từ environment variables (`EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_USE_TLS`), không hardcode credential.
- Khi SMTP trống hoặc email bị tắt, các chức năng chính (đăng nhập, phân quyền, quản lý văn bằng) không bị lỗi.
- Không tự gửi email khi chưa có cấu hình hợp lệ.
- Trong M1: không bắt buộc xác thực email, không bắt buộc gửi email đặt lại mật khẩu, không phụ thuộc email để đăng nhập và phân quyền.
- Phương thức khôi phục mật khẩu trong giai đoạn chưa có SMTP: Admin đặt lại mật khẩu cho Staff theo quy trình RBAC đã thống nhất.
- Các chức năng email có thể triển khai sau (giai đoạn M2/M3): xác thực email, đặt lại mật khẩu qua email, thông báo nghiệp vụ, thông báo cấp/diều chỉnh/thu hồi văn bằng.

### 7.9 Cài đặt hệ thống (System Settings) — School Branding và Base URL

#### 7.9.1 Mô hình cài đặt độc lập (Independent Installation)

VanBangSystem hỗ trợ triển khai nhiều installation độc lập, mỗi installation phục vụ đúng **một trường học**. Đây **KHÔNG** là Multi-tenancy.

| Tiêu chí | Hệ thống VanBangSystem | Multi-tenancy (không áp dụng) |
|----------|------------------------|-------------------------------|
| Database | Mỗi installation có database riêng | Cùng database, phân biệt bằng tenant_id |
| Cấu hình | Mỗi installation có file `.env` riêng | Cùng cấu hình, điều khiển qua metadata |
| Persistent media | Mỗi installation có thư mục `media/` riêng | Cùng thư mục media, phân biệt theo tenant |
| Source code | Một bộ source code tái sử dụng cho nhiều installation | Một bộ source code cho tất cả tenant |
| Đồng bộ dữ liệu | Không có đồng bộ hai chiều giữa các installation | Có thể có đồng bộ dữ liệu giữa các tenant |
| Thay đổi branding | Không cần sửa source code, cấu hình qua .env và database | Thay đổi qua cấu hình tenant |

- Một installation chỉ phục vụ một trường.
- Mỗi trường có database riêng.
- Mỗi trường có cấu hình riêng.
- Không có database dùng chung giữa các trường.
- Không có cơ chế đồng bộ hai chiều.
- Không tạo Multi-tenancy.
- Không cần sửa source code để đổi tên trường, logo, banner hoặc domain theo cấu hình được hỗ trợ.

#### 7.9.2 Thông tin trường học (School Information)

- **Tên trường:** Lưu theo từng installation, không hardcode trong source code. Admin có thể thay đổi tên trường. Tên trường được sử dụng tại giao diện quản trị và các tài liệu/văn bằng phù hợp (ví dụ hiển thị trên header trang quản trị, trên PDF văn bằng nếu có).
- Trường lưu trữ: tên trường lưu trong database (bảng cài đặt hệ thống) hoặc file cấu hình persistent, không nằm trong source code.

#### 7.9.3 Quản lý logo (Logo Management)

Admin có quyền thực hiện các thao tác sau đối với logo:
- Upload logo.
- Thay thế logo.
- Xóa logo.
- Xem trước logo.

**Yêu cầu lưu trữ:**
- Logo phải được lưu trong **persistent media storage** (thư mục `media/` hoặc equivalent theo `MEDIA_ROOT`), không phụ thuộc filesystem tạm của container.
- Đường dẫn logo lưu trong cấu hình hệ thống (database hoặc file cấu hình persistent), không hardcode trong source code.
- Logo phải được backup, restore và migration cùng installation.

#### 7.9.4 Quản lý banner (Banner Management)

Admin có quyền thực hiện các thao tác sau đối với banner:
- Upload banner.
- Thay thế banner.
- Xóa banner.
- Xem trước banner.

**Yêu cầu lưu trữ:**
- Banner phải được lưu trong **persistent media storage** (cùng thư mục `media/` với logo).
- Logo và banner phải được backup, restore và migration cùng installation.

#### 7.9.5 Quản lý Base URL / Domain (Base URL Management)

Admin cần có khu vực khai báo Base URL trong giao diện quản trị. Ví dụ các giá trị hợp lệ:
- `http://localhost` (chỉ truy cập từ chính máy đang chạy localhost)
- `http://192.168.1.100:3000` (truy cập LAN qua IP LAN)
- `https://thanhcomputer.zapto.org/`
- `https://domain-cua-truong.vn/`

**Phân biệt ba loại URL:**

| Loại | Ý nghĩa | Ví dụ |
|------|---------|-------|
| Base URL Admin khai báo | Giá trị admin nhập trong giao diện cài hệ thống | `https://domain-cua-truong.vn/` |
| Base URL đã được xác thực | Giá trị sau khi kiểm tra DNS, SSL, khả năng truy cập | `https://domain-cua-truong.vn/` (sau xác thực) |
| Base URL thực tế deployment sử dụng | Giá trị Nginx, Django, Next.js dùng tại runtime | `https://domain-cua-truong.vn/` (trong .env VPS) |

**Các thành phần bảo mật liên quan (phải được cập nhật khi domain thay đổi):**

| Thành phần | Yêu cầu |
|------------|---------|
| Django `ALLOWED_HOSTS` | Phải chứa domain thực tế. Không được để giá trị database tự động thay đổi hoặc vô hiệu hóa cơ chế bảo mật. |
| CSRF trusted origins | Phải chứa domain thực tế. |
| CORS | Chỉ cho phép origin của frontend được phép (không `*`). |
| HTTPS | Bắt buộc khi triển khai Online (Nginx SSL termination, port 443). |
| Reverse proxy | Nginx forward `/api/*` → Django (port 8000), `/` → Next.js (port 3000). |
| Frontend API URL | Lấy từ `.env`, không hardcode. |
| Public verification URL | `https://<domain>/public/verify/diploma/{number}/`. |

**Quy tắc:**
- Không cho phép giá trị database tự động thay đổi hoặc vô hiệu hóa các cơ chế bảo mật (ALLOWED_HOSTS, CSRF, CORS, HTTPS).
- Không hardcode tên trường, logo, banner, domain trong source code.
- `localhost` chỉ truy cập được từ chính máy đang sử dụng localhost. Truy cập LAN cần IP LAN hoặc hostname phù hợp.

#### 7.9.6 Quan hệ với Local-to-VPS Migration

Khi chuyển Local lên VPS (xem mục 13), phải bảo toàn các nội dung sau cho mỗi installation:

| Nội dung | Vị trí lưu trữ | Hành động khi migration |
|----------|---------------|------------------------|
| Tên trường | Database (bảng cài hệ thống) | Import qua SQL, không thay đổi |
| Logo | Persistent media `media/` | Sao chép thư mục `media/` cùng backup |
| Banner | Persistent media `media/` | Sao chép thư mục `media/` cùng backup |
| Base URL / Domain | File `.env` | Cập nhật giá trị cho domain VPS mới |
| Database riêng | MySQL 8.4 LTS | `mysqldump` export/import |
| Secrets | File `.env` | Sao chép file `.env` qua kênh an toàn |

- Chỉ thay đổi cấu hình deployment cần thiết cho môi trường VPS (domain, host, SSL, v.v.).
- Không sửa source code khi chuyển installation.
- Không tạo ứng dụng thứ hai. Không duy trì hai nơi cùng ghi dữ liệu. Chỉ một database active writer sau cutover.

---

## 8. Kiểm thử

### 8.1 Loại kiểm thử

| Loại | Công cụ đề xuất | Phạm vi |
|------|----------------|---------|
| Unit test | pytest | Models, services, serializers, permission classes |
| Integration test | pytest + Django TestClient | API endpoints, database constraints |
| E2E test | Playwright | Luồng người dùng thực (login → tạo học viên → cấp văn bằng → tra cứu công khai) |
| Kiểm thử phân quyền | Custom test cases | Mỗi role thử truy cập endpoint không được phép → phải nhận 403 |
| Kiểm thử quy trình văn bằng | Test scripts | Draft → Issued (trực tiếp/phê duyệt) → Adjusted → Revoked → Reissued |
| Kiểm thử mã văn bằng | Test scripts | Định dạng `HV + DDMMYYYY + 6 chữ số`, UNIQUE, xử lý trùng mã, concurrency |
| Kiểm thử PDF | Test scripts | Xuất PDF on-demand, không lưu file lâu dài, tạo PDF từ dữ liệu hiện tại tại thời điểm xuất |
| Kiểm thử backup | Test scripts | Backup một lần mỗi ngày vào cuối ngày, xóa bản cũ nhất khi đủ 180 bản, Admin xuất backup, chỉ Admin |
| Kiểm thử Audit Log | Test scripts | Retention 6 tháng, tự động xóa quá hạn, Admin sửa/xóa |
| Kiểm thử bảo mật | Test scripts | JWT HttpOnly Secure Cookie, CSRF token, rate limiting, phòng SQL injection, không ghi secret vào log |
| Kiểm thử backup mã hóa | Test scripts | Backup mã hóa AES-256-GCM, quản lý khóa độc lập, kiểm tra toàn vẹn sau giải mã, không lưu khóa trong archive |
| Kiểm thử restore | Test scripts | Restore từ backup đã mã hóa, lấy khóa theo quy trình cấp quyền, kiểm tra tính toàn vẹn sau restore |

### 8.2 Tiêu chí nghiệm thu (PASS/FAIL/BLOCKED)

- **PASS:** Tất cả test cases bắt buộc (Critical/High) chạy thành công, không còn lỗi Critical/High mở.
- **FAIL:** Có ít nhất 1 test case Critical/High thất bại, hoặc có lỗi Critical/High chưa sửa.
- **BLOCKED:** Không thể chạy test do thiếu mã nguồn, API, CSDL, tài khoản test hoặc môi trường.

---

## 9. Quyết định kiến trúc đã thống nhất (áp dụng 8 quyết định của chủ dự án TASK-007)

| Mục | Quyết định |
|-----|------------|
| Frontend | Next.js (App Router) + React + TypeScript + Tailwind CSS |
| Backend | Python + Django + Django REST Framework |
| Database | MySQL 8.4 LTS |
| Background | Redis + Celery |
| Deployment | Docker Compose + Nginx + Ubuntu VPS |
| Multi-tenancy | KHÔNG (không chia sẻ database giữa các trường; hỗ trợ nhiều installation độc lập, mỗi installation một trường, database riêng — xem mục 7.9.1) |
| Xử lý nghiệp vụ | Django DRF (không dùng Next.js API Routes làm backend nghiệp vụ) |
| Giao diện | Next.js (chỉ gọi API Django) |
| Xác thực | JWT (Access + Refresh) trong HttpOnly Secure Cookie (SameSite=Strict) |
| Tra cứu công khai | Chỉ trả về sáu trường công khai, rate-limited, tiếng Việt |
| Ngôn ngữ hệ thống | Tiếng Việt duy nhất, không i18n, không module quản lý ngôn ngữ |
| Mã văn bằng | `HV + DDMMYYYY + 6 chữ số ngẫu nhiên`, UNIQUE constraint, xử lý concurrency |
| Quyết định 1 | Admin cấp văn bằng trực tiếp, không bắt buộc qua bước phê duyệt |
| Quyết định 2 | Khi cấp lại, văn bằng cũ chuyển `legal_status = revoked`, tạo văn bằng mới với mã mới |
| Quyết định 3 | Điều chỉnh văn bằng đã phát hành phải tạo bản ghi cấp phát mới, bảo toàn phiên bản cũ, KHÔNG dùng `replacement_of_diploma_id` |
| Quyết định 4 | Tra cứu công khai chỉ hiển thị: Họ và tên, Số hiệu văn bằng, Loại văn bằng, Ngày cấp, Trạng thái, Đơn vị cấp |
| Quyết định 5 | Nếu sử dụng quy trình phê duyệt, người tạo và người phê duyệt phải là hai người khác nhau |
| Quyết định 6 | Mỗi môn học thuộc chính xác một chương trình đào tạo |
| Quyết định 7 | Admin có toàn quyền tuyệt đối, kể cả sửa và xóa dữ liệu lịch sử |
| Quyết định 8 (TASK-007) | PDF xuất on-demand, không lưu lâu dài; Backup một lần mỗi ngày vào cuối ngày, giữ tối đa 180 bản (180 ngày), Asia/Ho_Chi_Minh, chỉ Admin xuất; Audit Log 6 tháng, tự động xóa, Admin sửa/xóa; Domain `thanhcomputer.zapto.org`, timezone `Asia/Ho_Chi_Minh`, SMTP trống |
| Quyết định 10 (TASK-008B) | Chính sách FK: RESTRICT cho quan hệ quan trọng (văn bằng gốc↔liên kết, văn bằng cũ↔cấp lại, văn bằng mới↔cũ trỏ về, văn bằng↔học viên, văn bằng↔loại văn bằng); SET NULL có chọn lọc cho quan hệ tùy chọn (văn bằng↔lịch sử, văn bằng↔mẫu, văn bằng↔quyết định tốt nghiệp, văn bằng↔người thực hiện). KHÔNG dùng CASCADE hàng loạt. KHÔNG SET NULL cho cột NOT NULL. Hỗ trợ Soft Delete (`is_deleted`, `deleted_at`, `deleted_by`). Phân biệt trạng thái: valid / revoked / Soft Deleted / Hard Deleted. |
| Quyết định 11 (TASK-008B) | SMTP không bắt buộc trong M1. Thiết kế module gửi email có thể bật/tắt qua cấu hình. SMTP từ environment variables, không hardcode. Khi SMTP trống, chức năng chính không bị lỗi. Không tự gửi email khi chưa có cấu hình hợp lệ. |
| Quyết định 12 (TASK-008B) | Tách hai trường lý do: `adjustment_reason` (chỉ dùng cho adjustment) và `replacement_reason` (chỉ dùng cho reissue). CHECK constraints bảo đảm không đồng thời có giá trị cả hai và không mâu thuẫn với `change_type`. `adjustment_reason`: `CORRECTION_PERSONAL_INFO`, `CORRECTION_ACADEMIC_INFO`, `CORRECTION_DIPLOMA_INFO`, `CORRECTION_ADMINISTRATIVE_ERROR`, `OTHER` (nếu chọn OTHER bắt buộc nhập mô tả). `replacement_reason`: `DAMAGED`, `LOST`, `ILLEGIBLE`, `ADMINISTRATIVE_REPLACEMENT`, `OTHER` (nếu chọn OTHER bắt buộc nhập mô tả). Adjustment và Reissue giữ riêng biệt về nghiệp vụ và dữ liệu. |

---

## 10. Rủi ro và giới hạn quyền Admin tuyệt đối (cần chủ dự án nhận thức)

- Admin có quyền xóa/sửa văn bằng đã phát hành → tra cứu công khai sẽ trả về "không tìm thấy" nếu văn bằng bị xóa. Rủi ro pháp lý cao.
- Admin có quyền xóa/sửa Audit Logs → dữ liệu truy vết có thể bị thiếu. Audit Log lưu 6 tháng, tự động xóa quá hạn. Không có hệ thống lưu trữ nhật ký bên ngoài (WORM, SIEM, blockchain) trừ khi chủ dự án phê duyệt.
- Admin có quyền xóa/sửa lịch sử văn bằng → có thể làm gãy chuỗi liên kết (`original_diploma_id`, `replacement_of_diploma_id`, `superseded_by_diploma_id`). FK dùng `ON DELETE SET NULL` để giảm thiểu lỗi tham chiếu, nhưng dữ liệu lịch sử sẽ bị mất liên kết.
- Khuyến nghị: Cân nhắc giới hạn quyền xóa Audit Logs (chỉ xem, tìm kiếm, export) hoặc yêu cầu MFA + lý do khi xóa.
- PDF không lưu lâu dài → nếu cần tra cứu lại PDF cũ, phải tạo PDF mới từ dữ liệu hiện tại tại thời điểm xuất (Phương án B). Nếu dữ liệu nguồn (thông tin học viên) hoặc mẫu văn bằng đã thay đổi, PDF mới sẽ khác PDF đã xuất trước đó.

---

## 11. Vấn đề còn chờ chủ dự án xác nhận

Dưới đây là các vấn đề **chưa** được chủ dự án xác định, cần xác nhận trước khi triển khai nghiệp vụ tương ứng:

Không còn vấn đề nào trong danh sách mở.

Các vấn đề sau đã được chủ dự án xác định trong ARCHITECTURE-REVIEW-FIX-01 và **không còn nằm trong danh sách mở**:

- Danh sách giá trị `adjustment_reason`: `CORRECTION_PERSONAL_INFO`, `CORRECTION_ACADEMIC_INFO`, `CORRECTION_DIPLOMA_INFO`, `CORRECTION_ADMINISTRATIVE_ERROR`, `OTHER` (nếu chọn OTHER bắt buộc nhập mô tả). Áp dụng CHECK constraint và serializer.
- Quy trình xóa học viên/loại văn bằng còn văn bằng liên kết: RESTRICT hard delete. Không xóa dữ liệu văn bằng. Cho phép deactivate/soft delete nếu phù hợp với mô hình dữ liệu. Không phá vỡ lịch sử và quan hệ dữ liệu.
- Danh sách giá trị `replacement_reason`: `DAMAGED`, `LOST`, `ILLEGIBLE`, `ADMINISTRATIVE_REPLACEMENT`, `OTHER` (nếu chọn OTHER bắt buộc nhập mô tả). Áp dụng CHECK constraint và serializer.
- Adjustment và Reissue giữ riêng biệt về nghiệp vụ và dữ liệu.
- Mã hóa backup: Tất cả file backup (database, persistent media, secrets) phải được mã hóa bằng AES-256-GCM hoặc giải pháp tương đương có authenticated encryption. Khóa mã hóa quản lý độc lập với backup archive. Không lưu khóa trong Git, source code hoặc cùng archive. Bổ sung quy trình cấp quyền lấy khóa, mã hóa, giải mã và restore. Bổ sung kiểm tra tính toàn vẹn sau giải mã. Không tự thêm dịch vụ cloud trả phí hoặc dịch vụ quản lý khóa bên ngoài.

Các vấn đề sau đã được chủ dự án xác định trong TASK-008B và **không còn nằm trong danh sách mở**:

- Chính sách Foreign Key khi Admin xóa dữ liệu: Phương án R — RESTRICT + SET NULL có chọn lọc + Soft Delete. Bảng chính sách cụ thể cho 9 quan hệ tại mục 5.3.
- SMTP và Email: Phương án B — M1 không bắt buộc cấu hình SMTP. Thiết kế module gửi email có thể bật/tắt qua cấu hình. SMTP từ environment variables, không hardcode. Khi SMTP trống, chức năng chính không bị lỗi.
- Lý do điều chỉnh và cấp lại: Phương án C — Tách hai trường `adjustment_reason` (chỉ cho adjustment) và `replacement_reason` (chỉ cho reissue). CHECK constraints bảo đảm không đồng thời có giá trị cả hai.

---

## 12. Tóm tắt thay đổi so với bản thiết kế trước (TASK-006)

1. **Ngôn ngữ:** Thêm quyết định tiếng Việt duy nhất, không i18n, không module quản lý ngôn ngữ.
2. **Mã văn bằng:** Định dạng cụ thể `HV + DDMMYYYY + 6 chữ số ngẫu nhiên`, UNIQUE constraint, xử lý concurrency (transaction + SELECT FOR UPDATE/retry).
3. **Quy trình phê duyệt:** Rõ ràng hơn — Admin trực tiếp (không bắt buộc phê duyệt), Staff tạo hồ sơ + gửi duyệt, Admin duyệt/từ chối, tạo≠duyệt (`created_by != approved_by`).
4. **Điều chỉnh vs cấp lại:** Adjustment KHÔNG dùng `replacement_of_diploma_id`, bản cũ giữ nguyên `legal_status`; Cấp lại: bản cũ → `revoked` (cố định), tạo bản mới với mã mới.
5. **PDF:** On-demand, không lưu lâu dài (xóa `pdf_url` field, xóa private storage/signed URL), trả trực tiếp HTTP response, MySQL 8.4 LTS lưu đủ dữ liệu lịch sử để tái tạo PDF.
6. **Backup:** Một lần mỗi ngày vào cuối ngày, giữ tối đa 180 bản (180 ngày), Asia/Ho_Chi_Minh, lưu trên VPS, Admin xuất/tải backup, chỉ Admin.
7. **Audit Log:** Lưu 6 tháng, tự động xóa quá hạn, Admin sửa/xóa (KHÔNG bất biến), thay thế quy định 5 năm trước.
8. **Cấu hình:** Domain `https://thanhcomputer.zapto.org/`, timezone `Asia/Ho_Chi_Minh`, SMTP trống.
9. **API:** Thêm 3 endpoint phê duyệt (`submit-for-approval`, `approve`, `reject`), 4 endpoint backup (`backups/`, `trigger/`, `download/`, `status/`), xóa `pdf_url` khỏi `diplomas_diploma`.
10. **Celery:** Xóa task xuất PDF, thêm task backup tự động một lần mỗi ngày vào cuối ngày (giữ tối đa 180 bản), thêm task dọn dẹp audit log (quá 6 tháng).
11. **Chính sách FK và Soft Delete (TASK-008B):** Thêm `is_deleted`, `deleted_at`, `deleted_by` vào `diplomas_diploma`. RESTRICT cho 5 quan hệ quan trọng, SET NULL có chọn lọc cho 4 quan hệ tùy chọn, KHÔNG dùng CASCADE hàng loạt, KHÔNG SET NULL cho cột NOT NULL. Hỗ trợ Soft Delete. Phân biệt valid / revoked / Soft Deleted / Hard Deleted.
12. **SMTP không bắt buộc trong M1 (TASK-008B):** Thiết kế module gửi email có thể bật/tắt, SMTP từ env vars, không hardcode. Khi SMTP trống, chức năng chính không bị lỗi.
13. **Tách trường lý do (TASK-008B):** Thêm `adjustment_reason` (chỉ cho adjustment) và giữ `replacement_reason` (chỉ cho reissue). CHECK constraints bảo đảm không đồng thời có giá trị cả hai.

---

## 13. Portability và Local-to-VPS Migration (TASK-009A)

### 13.1 Nguyên tắc portability

VanBangSystem được thiết kế theo mô hình **Portable Self-hosted Application — Local First, Move to Online**:

- Chỉ có **một bộ source code gốc**, dùng cho cả Local và VPS.
- Chỉ có **một kiến trúc ứng dụng và cấu trúc dữ liệu thống nhất**.
- Local là môi trường vận hành ban đầu; VPS là chính hệ thống Local sau khi di chuyển.
- Không xây dựng hai phiên bản Local và Online riêng biệt.
- Không yêu cầu đồng bộ dữ liệu hai chiều giữa Local và VPS.
- Không phụ thuộc bắt buộc vào VPS, aaPanel hoặc nhà cung cấp hosting cụ thể.
- Không sửa source code chỉ vì chuyển từ Local sang VPS. Chỉ thay đổi cấu hình môi trường, địa chỉ truy cập, domain, HTTPS và thông số kết nối cần thiết.

### 13.2 Source code portability

| Yêu cầu | Cách thực hiện |
|---------|---------------|
| Không viết cứng domain hoặc IP Local | Tất cả URL (APP_URL, FRONTEND_URL, BACKEND_API_URL, ALLOWED_HOSTS, CORS_ALLOWED_ORIGINS, CSRF_TRUSTED_ORIGINS) lấy từ biến môi trường (.env). Không hardcode domain trong source code. |
| Không phụ thuộc đường dẫn tuyệt đối | Sử dụng đường dẫn tương đối trong ứng dụng. Đường dẫn lưu trữ file (media, static, uploads) cấu hình qua biến môi trường (MEDIA_ROOT, STATIC_ROOT). |
| Không phụ thuộc cấu hình VPS cụ thể | Cấu hình Nginx, Docker Compose, MySQL host/port lấy từ .env. VPS chỉ cần cung cấp runtime environment (Docker, MySQL, Redis). |
| Cấu hình tách biệt với source code | Tất cả secret và config nằm trong file `.env` (không commit vào Git). Source code chỉ đọc từ `os.environ.get()`. |
| Cùng source code trên Local và VPS | Docker Compose định nghĩa các service (Next.js, Django, MySQL, Redis, Celery, Nginx). Cùng `docker-compose.yml` dùng cho cả hai môi trường, chỉ khác file `.env`. |

**Trả lời câu hỏi 1 & 2:**
- Có, có thể chạy cùng một bộ source code trên Local và VPS.
- Không, khi chuyển lên VPS **không cần sửa source code**. Chỉ cần thay đổi file `.env` (domain, host, port, credentials, secret keys).

### 13.3 Database portability (MySQL 8.4 LTS)

**Quy trình backup/restore:**

1. **Export (Local):**
   - `mysqldump -u <user> -p<password> <database_name> > backup_<date>.sql`
   - Backup đầy đủ: tất cả bảng, dữ liệu, index, constraint, quan hệ FK, CHECK constraints.
   - Bảo toàn tài khoản MySQL và phân quyền (dump `--all-databases` hoặc dump user grants riêng).
   - Không reset `AUTO_INCREMENT` của các bảng quan trọng (diploma_number, v.v.) để mã văn bằng không thay đổi.

2. **Import (VPS):**
   - `mysql -u <user> -p<password> <database_name> < backup_<date>.sql`
   - Kiểm tra sau import: đếm số lượng bản ghi bảng chính (diplomas_diploma, students_student, accounts_user, v.v.) so với Local.
   - Kiểm tra tồn tại của index, UNIQUE constraint, CHECK constraint, FK quan hệ.
   - Kiểm tra tài khoản Django (`AUTH_USER_MODEL`) có thể đăng nhập với mật khẩu cũ.

3. **Kiểm tra tính toàn vẹn (MySQL 8.4 LTS):**

   **3.1 Kiểm tra cấu trúc Django (`python manage.py check`):**
   - Chạy lệnh `python manage.py check` để xác nhận models khớp với schema database hiện tại.
   - Không dùng lệnh này để thay thế kiểm tra dữ liệu MySQL thực tế.

   **3.2 Kiểm tra dữ liệu và quan hệ MySQL:**
   - Đếm số lượng bản ghi bảng chính (`diplomas_diploma`, `students_student`, `accounts_user`, v.v.) so với Local trước khi restore.
   - Kiểm tra tồn tại của index, UNIQUE constraint, CHECK constraint, FK quan hệ.
   - Kiểm tra chuỗi liên kết văn bằng (`original_diploma_id`, `replacement_of_diploma_id`, `superseded_by_diploma_id`) không bị gãy.
   - Kiểm tra tài khoản Django (`AUTH_USER_MODEL`) có thể đăng nhập với mật khẩu cũ.

   **3.3 Kiểm tra đối tượng database MySQL:**
   - Kiểm tra tồn tại của views, stored procedures, stored functions, triggers, events.
   - Kiểm tra quyền truy cập và DEFINER của routines, triggers, views khi có sử dụng.
   - Kiểm tra SQL mode và timezone cần thiết nếu ảnh hưởng đến hành vi database.

4. **Checklist backup/restore MySQL 8.4 LTS (Backup và Restore):**

   **4.1 Trước khi backup:**
   - Xác định character set và collation của database, tables và columns cần bảo toàn.
   - Liệt kê các views, stored procedures, stored functions, triggers, events cần xuất trong backup.
   - Xác định quyền truy cập và tài khoản MySQL cần thiết để thực hiện backup/restore.

   **4.2 Quá trình backup:**
   - Sử dụng `mysqldump` với tùy chọn xuất đầy đủ routines, triggers, events, views và dữ liệu.
   - Kiểm tra file backup sau khi tạo (không rỗng, dung lượng hợp lý).
   - Không reset `AUTO_INCREMENT` của các bảng quan trọng (ví dụ mã văn bằng) để dữ liệu không thay đổi.

   **4.3 Quá trình restore:**
   - Import file backup qua `mysql` vào database đích MySQL 8.4 LTS.
   - Kiểm tra charset/collation sau import khớp với database nguồn.
   - Kiểm tra số lượng bản ghi bảng chính so với bản backup nguồn.
   - Kiểm tra quan hệ khóa ngoại (FK), UNIQUE, CHECK constraints tồn tại và hoạt động.
   - Kiểm tra khả năng truy cập các views, stored procedures, stored functions, triggers, events cần thiết.
   - Kiểm tra tài khoản Django có thể đăng nhập và truy cập dữ liệu sau restore.
   - Không xóa backup cũ nếu bản backup mới chưa được kiểm tra tính toàn vẹn thành công.

   **4.4 Sau khi restore:**
   - Chạy `python manage.py check` để xác nhận models khớp với schema đã restore.
   - Kiểm tra dữ liệu văn bằng, học viên, tài khoản đã khôi phục đầy đủ.
   - Xác nhận không có dữ liệu mồ côi hoặc lỗi tham chiếu FK.

**Khác biệt phiên bản MySQL:** Cả Local và VPS đều dùng MySQL 8.4 LTS. Nếu phát sinh khác biệt phiên bản (ví dụ Local dùng MySQL 8.0, VPS dùng MySQL 8.4), cần kiểm tra tính tương thích của cú pháp SQL dump trước khi import.

**Trả lời câu hỏi 4 & 7:**
- Export/import toàn bộ database MySQL (tất cả bảng, dữ liệu, index, constraint, quan hệ) qua `mysqldump` / `mysql`.
- Sau khi import SQL, hệ thống có thể tiếp tục dùng tài khoản cũ (mã hóa password Argon2id lưu trong database, không thay đổi khi di chuyển).

### 13.4 Phân loại dữ liệu cần chuyển

Không gộp tất cả file thành một nhóm. Phải phân loại thành ba nhóm:

**A. Source code và thành phần triển khai**
- Source code Backend (Django, Django REST Framework).
- Source code Frontend (Next.js, React, TypeScript).
- Dockerfile.
- `docker-compose.yml`.
- File cấu hình Nginx (nếu có).
- File khai báo dependency (`requirements.txt` / `pyproject.toml`, `package.json` / `package-lock.json`).
- Các thành phần triển khai cần thiết khác.

**B. Database và dữ liệu lưu trữ lâu dài**
- Database MySQL 8.4 LTS (toàn bộ bảng, dữ liệu, index, constraint, quan hệ FK).
- Các bản ghi văn bằng (diplomas_diploma, diplomas_diplomahistory).
- Tài khoản và phân quyền (accounts_user, accounts_role, accounts_permission, và các bảng liên kết).
- Lịch sử nghiệp vụ (diplomas_diplomahistory).
- Audit Log (audit_auditlog).
- File upload (thư mục `media/`).
- Logo, banner, template và các tài nguyên do người dùng tạo hoặc tải lên (thư mục `media/` và `templates/`). Logo và banner là persistent media, phải được backup, restore và migration cùng installation (xem mục 7.9.3, 7.9.4).

**C. Environment và secrets**
- Django `SECRET_KEY`.
- Các khóa và biến môi trường cần thiết khác.
- Thông tin kết nối database (DATABASE_HOST, DATABASE_PORT, DATABASE_NAME, DATABASE_USER, DATABASE_PASSWORD).
- Domain và URL (APP_URL, FRONTEND_URL, BACKEND_API_URL).
- Cấu hình HTTPS, CORS, CSRF và reverse proxy (ALLOWED_HOSTS, CORS_ALLOWED_ORIGINS, CSRF_TRUSTED_ORIGINS).

**Về staticfiles:** Không được coi tất cả file `staticfiles/` là dữ liệu lâu dài một cách mặc định. Phải xác định cách Frontend và Backend đang build, phục vụ static assets để quyết định file nào cần sao chép và file nào có thể tái tạo (ví dụ chạy `npm run build` và `python manage.py collectstatic` trên VPS). Chỉ sao chép `staticfiles/` nếu nó chưa có sẵn hoặc không thể tái tạo từ source code.

**Không phải file PDF:** Hệ thống không lưu file PDF lâu dài (PDF xuất on-demand theo mục 7.5). Không cần sao chép file PDF.

**Quy tắc bảo mật:** Không đưa secrets vào Git, tài liệu công khai hoặc thư mục có thể truy cập trực tiếp từ Internet.

**Trả lời câu hỏi 3:** Danh sách chi tiết các thư mục và tài nguyên phải sao chép như bảng phân loại A, B, C ở trên.

### 13.5 Environment configuration

| Thông số | Local (máy chủ trường) | VPS (Online) | Ghi chú |
|----------|----------------------|--------------|---------|
| APP_ENV | `local` | `production` | Phân biệt môi trường |
| APP_URL | `http://localhost:3000` hoặc IP LAN | `https://<domain-online>/` | Domain truy cập frontend |
| FRONTEND_URL | `http://localhost:3000` | `https://<domain-online>/` | Dùng cho CORS, redirect |
| BACKEND_API_URL | `http://localhost:8000/api/v1/` | `https://<domain-online>/api/v1/` | Dùng cho Next.js gọi Django |
| DATABASE_HOST | `localhost` hoặc `127.0.0.1` | `localhost` hoặc `db` (Docker service name) | MySQL host |
| DATABASE_PORT | `3306` | `3306` | MySQL port |
| DATABASE_NAME | `vanbang_db` | `vanbang_db` | Tên database |
| DATABASE_USER | `vanbang_user` | `vanbang_user` | MySQL user |
| DATABASE_PASSWORD | `<local_password>` | `<vps_password>` | Lấy từ .env, không hardcode |
| ALLOWED_HOSTS | `localhost,127.0.0.1,<IP LAN>` | `<domain-online>` | Django ALLOWED_HOSTS |
| CORS_ALLOWED_ORIGINS | `http://localhost:3000` | `https://<domain-online>` | Django CORS |
| CSRF_TRUSTED_ORIGINS | `http://localhost:3000` | `https://<domain-online>` | Django CSRF |
| HTTPS/proxy | Không cần (mạng LAN nội bộ) | Cần (Nginx SSL termination, port 443) | VPS cần SSL certificate |
| Static files | `/app/staticfiles/` | `/app/staticfiles/` | Đường dẫn tương đối |
| Media files | `/app/media/` | `/app/media/` | Đường dẫn tương đối |
| Redis | `redis://localhost:6379/0` | `redis://redis:6379/0` (Docker) hoặc localhost | Celery broker |
| Celery | Local worker | VPS worker | Xử lý tác vụ nền |

**Quy tắc bảo vệ .env và secrets:**

- Không commit file `.env` lên Git.
- Không đặt file `.env` trong thư mục public hoặc thư mục có thể truy cập trực tiếp từ Internet.
- Không ghi secrets (mật khẩu database, Django SECRET_KEY, v.v.) vào application log, Docker log hoặc bất kỳ log nào.
- Khi chuyển Local lên VPS phải truyền file cấu hình `.env` qua kênh an toàn (SCP, SFTP, hoặc phương án mã hóa tương đương); không gửi qua email plain text hoặc mesaging app không mã hóa.
- Giới hạn quyền đọc file `.env` trên VPS (ví dụ `chmod 600 .env`, chỉ user chạy ứng dụng mới có quyền đọc).
- Kiểm tra lại các giá trị trong `.env` theo môi trường VPS trước khi khởi chạy (domain, host, port, credentials).
- Không công khai mật khẩu database, Django SECRET_KEY trong báo cáo, tài liệu public, Git hoặc source code.

**Trả lời câu hỏi 6:** Domain Local (`http://localhost:3000` hoặc IP LAN) được thay bằng domain Online (`https://<domain-online>/`) trong file `.env` trên VPS (các biến `APP_URL`, `FRONTEND_URL`, `BACKEND_API_URL`, `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS`). Không cần sửa source code.

### 13.7 Deployment packaging

Dự án sử dụng Docker Compose (theo quyết định kiến trúc mục 9). Cách đóng gói:

- **Local:** Chạy `docker-compose up -d` với file `.env` local. Truy cập qua `http://localhost:3000` (mạng LAN).
- **VPS:** Chạy `docker-compose up -d` với file `.env` production. Truy cập qua `https://<domain-online>/` (Nginx SSL termination).

Không tự ý biến Docker thành yêu cầu bắt buộc nếu chưa được Project Owner phê duyệt. Nếu không dùng Docker, quy trình triển khai tương tự: cài Python, Node.js, MySQL, Redis, Celery, Nginx trên VPS, cấu hình `.env`, build và chạy ứng dụng.

**Trả lời câu hỏi 1:** Có, cùng một bộ source code và cùng quy trình triển khai (Docker Compose) dùng cho cả Local và VPS.

### 13.8 Migration procedure (Local → VPS)

#### Pre-migration checklist (trước khi chuyển)

- [ ] Dừng các thao tác ghi dữ liệu trên Local (ngừng cấp văn bằng, điều chỉnh, thu hồi, v.v.).
- [ ] Sao lưu database MySQL (`mysqldump`).
- [ ] Sao lưu file `.env` (chứa `DJANGO_SECRET_KEY`, DB credentials, backup encryption key).
- [ ] Sao lưu khóa mã hóa backup (AES-256-GCM) tại vị trí bảo mật riêng biệt, không cùng archive backup.
- [ ] Sao lưu thư mục `media/`, `templates/`, `staticfiles/`.
- [ ] Sao lưu `docker-compose.yml`, `Dockerfile*`, `nginx.conf`, `requirements.txt`, `package.json`.
- [ ] Kiểm tra MySQL version Local và VPS phải khớp (MySQL 8.4 LTS).
- [ ] Chuẩn bị VPS: cài Docker, Docker Compose, Nginx, SSL certificate cho domain.
- [ ] Chuẩn bị domain Online và trỏ DNS về VPS.

#### Backup (Local)

```bash
mysqldump -u <DATABASE_USER> -p<DATABASE_PASSWORD> <DATABASE_NAME> > backup_$(date +%Y%m%d).sql
openssl enc -aes-256-gcm -salt -in backup_$(date +%Y%m%d).sql -out backup_$(date +%Y%m%d).sql.enc -pass file:<backup_key_file>
tar -czf assets_$(date +%Y%m%d).tar.gz media/ templates/ staticfiles/ .env docker-compose.yml
openssl enc -aes-256-gcm -salt -in assets_$(date +%Y%m%d).tar.gz -out assets_$(date +%Y%m%d).tar.gz.enc -pass file:<backup_key_file>
```

#### Transfer (Local → VPS)

- Sao chép `backup_<date>.sql` và `assets_<date>.tar.gz` lên VPS (qua SCP, SFTP, hoặc USB drive nếu VPS không có Internet).
- Sao chép source code (nếu chưa có trên VPS).

#### Restore (VPS)

```bash
# Giải mã file backup
openssl enc -d -aes-256-gcm -in backup_<date>.sql.enc -out backup_<date>.sql -pass file:<backup_key_file>
openssl enc -d -aes-256-gcm -in assets_<date>.tar.gz.enc -out assets_<date>.tar.gz -pass file:<backup_key_file>

# Kiểm tra tính toàn vẹn sau giải mã (checksum, dung lượng hợp lệ)

# Giải nén tài nguyên
tar -xzf assets_<date>.tar.gz

# Import database
mysql -u <DATABASE_USER> -p<DATABASE_PASSWORD> <DATABASE_NAME> < backup_<date>.sql

# Cấu hình .env trên VPS (thay domain, host, v.v.)
# Chạy Docker Compose
docker-compose up -d
```

#### Environment configuration (VPS)

- Cập nhật file `.env` trên VPS: thay `APP_URL`, `FRONTEND_URL`, `BACKEND_API_URL`, `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` bằng domain Online.
- Cấu hình Nginx: SSL termination, port 80/443, forward `/api/*` → Django, `/` → Next.js.
- Cấu hình HTTPS (SSL certificate cho domain Online).

#### Validation (sau khi khởi động VPS)

- [ ] Truy cập domain Online, đăng nhập với tài khoản Admin cũ (từ Local).
- [ ] Kiểm tra danh sách học viên, văn bằng đã chuyển đầy đủ.
- [ ] Tra cứu công khai một số văn bằng cũ (theo số văn bằng).
- [ ] Xuất PDF on-demand cho một văn bằng đã cấp.
- [ ] Kiểm tra chuỗi liên kết văn bằng (`original_diploma_id`, `replacement_of_diploma_id`, `superseded_by_diploma_id`).
- [ ] Kiểm tra Audit Log có dữ liệu từ Local.

#### Cutover (chuyển chính thức)

- Local không tiếp tục ghi dữ liệu độc lập.
- VPS trở thành nơi vận hành chính thức.
- Cân nhắc tạm thời chặn truy cập Local (ví dụ tắt dịch vụ Local hoặc chỉ cho phép đọc).

#### Rollback (nếu VPS không hoạt động đúng)

Phải phân biệt hai trường hợp:

**Trường hợp A — VPS chưa phát sinh dữ liệu mới**

Nếu quá trình chuyển đổi thất bại và VPS chưa nhận bất kỳ dữ liệu ghi mới nào:

- Có thể khôi phục Local bằng bản backup đã tạo trước thời điểm chuyển đổi.
- Kiểm tra database và các file cần thiết.
- Xác nhận Local hoạt động bình thường trước khi mở lại quyền ghi.

**Trường hợp B — VPS đã phát sinh dữ liệu mới**

Nếu VPS đã được sử dụng và có dữ liệu mới:

- Không được khôi phục Local bằng bản backup cũ trước thời điểm chuyển đổi vì có thể mất dữ liệu phát sinh trên VPS.
- Dừng ghi dữ liệu trên VPS.
- Backup database mới nhất của VPS.
- Backup toàn bộ file dữ liệu phát sinh hoặc thay đổi trên VPS.
- Chuyển các bản backup mới nhất về Local.
- Khôi phục database và file trên Local.
- Kiểm tra tính toàn vẹn dữ liệu.
- Chỉ mở lại hoạt động ghi trên Local sau khi xác nhận khôi phục thành công.

**Quy tắc duy nhất ghi dữ liệu:** Tại một thời điểm chỉ có một hệ thống được phép nhận dữ liệu ghi chính thức. Không cho phép Local và VPS cùng ghi dữ liệu độc lập sau khi chuyển đổi.

VPS có thể được xóa và triển khai lại sau khi khắc phục lỗi.

#### Chuyển ngược (VPS → Local)

- Có thể chuyển ngược theo quy trình ngược lại: backup database VPS, sao chép files, import lên Local, cấu hình `.env` cho Local.
- Cần đảm bảo không có dữ liệu mới được ghi trên VPS trong thời gian chuyển ngược (để tránh mất dữ liệu).

**Trả lời câu hỏi 9, 10, 11, 12:**
- Có, quy trình kiểm tra dữ liệu sau khi chuyển (validation checklist ở trên).
- Có, phương án rollback: quay lại Local từ backup trước khi dừng ghi.
- Có, tránh được Local và VPS cùng ghi dữ liệu độc lập: dừng ghi trên Local trước khi chuyển, VPS trở thành nơi duy nhất ghi dữ liệu.
- Có, có thể chuyển ngược từ VPS về Local theo quy trình ngược lại (backup VPS → import Local → cấu hình `.env` Local).

### 13.9 Vấn đề còn chờ Project Owner quyết định

**Các vấn đề sau không nằm trong danh sách chờ quyết định của TASK-009A:**

- **SSL certificate:** Là cấu hình triển khai tại thời điểm đưa hệ thống lên VPS. Không bắt buộc chọn trước nhà cung cấp SSL trong giai đoạn thiết kế kiến trúc. Giữ nguyên yêu cầu HTTPS khi triển khai Online.
- **VPS provider:** Hệ thống không phụ thuộc aaPanel hoặc nhà cung cấp VPS cụ thể. Không tự ý chọn dịch vụ trả phí. Không cần xác định trước trong thiết kế kiến trúc.
- **Offsite backup:** Chính sách đã được phê duyệt — backup lưu trên máy chủ, tự động mỗi ngày, giữ 180 bản. Admin có thể tải backup xuống để tự lưu trữ ở nơi khác. Offsite backup chỉ là đề xuất mở rộng trong tương lai, không phải quyết định đang chờ Project Owner.

---

*Tài liệu thiết kế kiến trúc tổng thể. Chưa viết mã nguồn, chưa cài package, chưa tạo database, chưa triển khai Docker/VPS.*