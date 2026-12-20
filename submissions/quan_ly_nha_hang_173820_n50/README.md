# CS-25: Lamsu — Hệ thống Quản lý Chuỗi Nhà hàng (`quan_ly_nha_hang_173820_n50`)

> Nền tảng quản lý vận hành chuỗi nhà hàng đa chi nhánh kết hợp ứng dụng đa nền tảng Flutter (Quản trị, Quản lý, Nhân viên, Máy tính bảng tại bàn — Guest Tablet) và máy chủ RESTful API Node.js/Express + MongoDB, số hóa khép kín từ đón khách, gọi món tại bàn, điều phối bếp (KDS) đến thanh toán VietQR và báo cáo doanh thu.

- **Case study:** `CS-25` (`quan_ly_nha_hang`) — Nhóm `173820_n50`
- **LIVE WEB APP (Vercel):** https://lamsu-app.vercel.app/
- **VIDEO DEMO:** https://drive.google.com/file/d/1Lzhunrs_JakZy2AiuVhgK7cdadi0SS6O/view?usp=drive_link

### Tài khoản Demo (4 vai trò chính — dữ liệu mẫu synthetic, 0 PII)

Hệ thống tại https://lamsu-app.vercel.app/ đã được nạp sẵn dữ liệu mẫu (2 chi nhánh `CN01`/`CN02`, 5 nhân sự, 6 bàn ăn, 8 món ăn, 3 đơn đã thanh toán hiển thị trên Dashboard KPI và 1 bàn đang phục vụ đồng bộ lên Tablet `table_01`) để giảng viên và nhóm review chéo trải nghiệm ngay không cần tạo lại dữ liệu từ đầu:

| Vai trò | Tên đăng nhập (Email / Username) | Mật khẩu | Phạm vi kiểm thử nhanh |
|---|---|---|---|
| **Quản trị viên chuỗi (`admin`)** | `admin@gmail.com` | `123456` | Quản lý toàn chuỗi, chi nhánh, nhân sự, thực đơn, xem Dashboard KPI & so sánh chi nhánh |

| **Quản lý chi nhánh (`manager`)** | `manager1@gmail.com` | `123456` | Quản lý chi nhánh `CN01`, sơ đồ bàn (Check-in/Đặt bàn/Check-out), nhân sự cơ sở & KPI cơ sở |
|
| **Máy tính bảng tại bàn (`guest`)** | `table01` | `123456` | Trải nghiệm Guest Tablet Bàn 01 (`CN01`): xem lời chào khách, duyệt thực đơn, gọi/gọi thêm món & quét mã VietQR |



## 1. Giới thiệu sản phẩm

- **Bài toán / người dùng đích:**
  - **Khách hàng nghiệp vụ (Customer):** Chủ chuỗi / Ban điều hành nhà hàng cần tập trung dữ liệu đa chi nhánh, kiểm soát doanh thu minh bạch và loại bỏ sai sót thủ công.
  - **Người dùng cuối (End-user):**
    1. **Quản trị viên chuỗi (`admin`):** Quản lý toàn bộ chi nhánh, bổ nhiệm/gỡ quản lý cơ sở, cấp tài khoản phân cấp, quản lý thực đơn chung và so sánh KPI giữa các chi nhánh.
    2. **Quản lý chi nhánh (`manager`):** Điều hành phạm vi một chi nhánh (`branchId`), quản lý hồ sơ nhân sự, sơ đồ bàn ăn, tài khoản Tablet bàn, thực đơn, hủy đơn và theo dõi cảnh báo vận hành.
    3. **Nhân viên cơ sở (`staff` — Phục vụ / Thu ngân / Bếp):** Đón khách check-in/đặt bàn, hỗ trợ gọi món, xử lý hàng đợi bếp (KDS FIFO), báo hết món và xác nhận thanh toán.
    4. **Thực khách tại bàn (`guest` — Guest Tablet):** Duyệt thực đơn còn món trên máy tính bảng tại bàn, tự gọi hoặc gọi thêm món, theo dõi tiến độ chế biến từng món và quét mã VietQR thanh toán.

- **Tính năng chính của MVP:**
  1. **Xác thực đa vai trò & Cô lập chi nhánh (RBAC):** Đăng nhập Email/Username, cấp phát tài khoản phân cấp (`admin`, `manager`, `staff`, `guest`), xác thực JWT (Access Token 1h / Refresh Token 7d), băm mật khẩu `bcrypt` và khóa phạm vi dữ liệu theo `branchId` / `tableId`.
  2. **Quản lý chuỗi Chi nhánh, Nhân sự & Thực đơn:** CRUD chi nhánh, bật/tắt trạng thái đồng bộ nhân sự, quản lý hồ sơ nhân viên (tìm kiếm gần đúng, phân trang, thống kê), quản lý thực đơn (giá gốc/khuyến mãi, món nổi bật, bật/tắt còn–hết hàng loạt, xóa mềm/khôi phục, tải ảnh `/uploads`).
  3. **Quản lý Sơ đồ bàn, Phiên sử dụng & Guest Tablet:** Quản lý bàn ăn theo sức chứa (2/4/6/8), đặt trước (`reserved`), check-in (`occupied`), mở/đóng `TableHistory`, cấp tài khoản Tablet bàn (`role: guest`) tự đồng bộ trạng thái bàn mỗi 4 giây và hiển thị lời chào cá nhân hóa.
  4. **Gọi món, Điều phối Bếp (KDS FIFO) & Thanh toán VietQR:** Gọi món/cộng dồn món vào đơn đang phục vụ (`serving`), tính tiền chuẩn phía máy chủ từ bảng `Menu`, màn hình bếp cập nhật từng món (`pending → cooking → ready → served / cancelled`), sinh mã VietQR động (`img.vietqr.io`) và tự động giải phóng bàn khi thanh toán (`cash`, `banking`, `card`).
  5. **Dashboard KPI, Cảnh báo vận hành & Báo cáo doanh thu đa kỳ:** Tổng hợp KPI ngày, % tăng trưởng so với hôm qua, so sánh hiệu quả từng chi nhánh, khung giờ cao điểm (`peak-hours`), món bán chạy (`best-sellers`), cảnh báo vận hành (`alerts`) và báo cáo doanh thu (`today`, `7days`, `month`, `year`).

## 2. Phạm vi MVP

| Trạng thái | Nội dung |
|---|---|
| ✅ Đã làm | Hoàn thiện đặc tả yêu cầu (24 FR, 10 NFR theo ISO/IEC 25010, FDD, Use Case, 03 Activity Diagram, DFD mức 0–1, RTM phủ 24/24 FR, dự thảo SRS IEEE 830); hoàn thiện Backend RESTful API (`lamsu-server` — 9 cụm route, 7 collection MongoDB, Swagger `/docs`, `/health`, deploy Render) và ứng dụng Flutter đa nền tảng (`lamsu-app` — 16 màn hình, Clean Architecture + BLoC, Guest Tablet, KDS, VietQR, Dashboard). |
| 🚧 Đang làm | Chuẩn hóa bộ dữ liệu synthetic mẫu, viết kiểm thử tự động (unit/integration test API & widget test Flutter) và đóng gói tài liệu kiến trúc C4 (C1–C2) + ERD vào báo cáo. |
| ⬜ Chưa làm | Tích hợp luồng CI tự động chạy test trên GitHub Actions, nâng cấp đồng bộ thời gian thực qua WebSocket/SSE thay cho cơ chế polling 4 giây và bổ sung kiểm thử chịu tải. |
| 🚫 Ngoài phạm vi | Hạch toán kế toán thuế/hóa đơn điện tử, quản lý định lượng tồn kho nguyên vật liệu chi tiết và tích hợp ứng dụng giao đồ ăn bên thứ ba. |

## 3. Kiến trúc & công nghệ

```mermaid
flowchart LR
    Admin["Quản trị viên (Admin)"] --> Client
    Manager["Quản lý chi nhánh (Manager)"] --> Client
    Staff["Nhân viên (PV / TN / Bếp)"] --> Client
    Guest["Thực khách tại bàn (Guest Tablet)"] --> Client

    subgraph Lamsu["Hệ thống Quản lý Chuỗi Nhà hàng Lamsu"]
        Client["lamsu-app\nFlutter (Clean Architecture + BLoC)\nAndroid / iOS / Web / Desktop"]
        API["lamsu-server\nNode.js + Express 5 + Mongoose 9\nJWT + RBAC + Swagger (/docs)"]
        DB[("MongoDB\n7 collections:\nauth, branches, staffs, tables,\ntablehistories, menu, orders")]
        Uploads["Static Storage\n(/uploads ảnh món ăn)"]
    end

    VietQR["Dịch vụ ngoài: VietQR\n(img.vietqr.io)"]

    Client -- "HTTPS / REST JSON (Bearer JWT)" --> API
    API -- "ODM Queries" --> DB
    API -- "Đọc / Ghi ảnh" --> Uploads
    Client -- "Sinh mã QR chuyển khoản động" --> VietQR
```

- **Ngôn ngữ / Framework & phiên bản:**
  - **Client (`lamsu-app`):** Flutter / Dart SDK `^3.11.5`, kiến trúc Clean Architecture + BLoC (`core_bloc`), `freezed ^3.1.0`, `injectable_generator`, `google_fonts`, `flutter_svg`, `image_picker`, đồng bộ cục bộ qua `LiveSyncBus` và phân quyền giao diện qua `RoleManager`.
  - **Backend (`lamsu-server`):** Node.js `>= 18.0.0`, Express `^5.2.1`, Mongoose `^9.10.1`, `jsonwebtoken ^9.0.3`, `bcrypt ^6.0.0`, `cors ^2.8.6`, `dotenv ^18.0.2`, `swagger-autogen ^2.23.7`, `swagger-ui-express ^5.0.1`, cấu hình triển khai cloud trên Render (`render.yaml`).
  - **Cơ sở dữ liệu:** MongoDB (7 collection: `auth`, `branches`, `staffs`, `tables`, `tablehistories`, `menu`, `orders`).
- **Cấu trúc mã nguồn & phân hệ chính:**
  - `lamsu-server/src/feature/`: 08 mô-đun độc lập (`auth`, `branch`, `staff`, `table` + `tablehistory`, `menu`, `order`, `dashboard`, `upload`) tổ chức theo lớp `route → controller → service → model`.
  - `lamsu-app/lib/feature/`: 16 tính năng giao diện (`login`, `register`, `home`, `branch`, `staff`, `add_staff`, `table`, `menu`, `guest_tablet`, `setting`, `information`, `change_password`, `lamsu_layout`, `support_center`, `terms_and_policies`, `app_version`).

## 4. Cài đặt & cách sử dụng

**Yêu cầu môi trường:**
- Node.js `>= 18.0.0` và npm
- MongoDB (cục bộ tại `mongodb://127.0.0.1:27017/lamsudatabase` hoặc MongoDB Atlas)
- Flutter SDK (hỗ trợ Dart `^3.11.5`) nếu chạy ứng dụng phía Client

**1. Khởi chạy Backend (`lamsu-server`):**

```bash
cd lamsu-server
npm install

# Tạo file .env từ mẫu (chỉnh MONGODB_URI và JWT_SECRET nếu cần)
cp .env.example .env

# Sinh tài liệu Swagger và chạy server (mặc định cổng 3000)
npm start
```

Sau khi chạy thành công:
- Kiểm tra trạng thái dịch vụ & MongoDB: `GET http://localhost:3000/health`
- Mở tài liệu OpenAPI / Swagger UI tương tác: `http://localhost:3000/docs`

**2. Khởi chạy Frontend (`lamsu-app`):**

```bash
cd lamsu-app
flutter pub get
flutter run
```

**Dữ liệu / tài khoản mẫu (synthetic — không chứa PII thật):**
- Sử dụng trực tiếp 4 tài khoản demo ở bảng **Tài khoản Demo** đầu README (`admin.demo@lamsu.local`, `manager.cn1@lamsu.local`, `staff.cn1@lamsu.local`, `table_01`).
- Nếu chạy trên môi trường MongoDB trống cục bộ, khởi tạo Admin root qua `POST /api/auth/register` hoặc chạy script nạp dữ liệu mẫu qua REST API (gồm 2 chi nhánh, 4 tài khoản 4 vai trò, 5 nhân sự, 6 bàn, 8 món ăn và 4 đơn hàng mẫu).

**Kịch bản sử dụng chính (End-to-End):**
1. **Tiếp đón khách & đồng bộ Tablet bàn (UC-01):** Đăng nhập `manager` hoặc `staff` → mở màn hình *Sơ đồ bàn* → chọn bàn trống (`available`) → bấm *Check-in*, nhập tên khách và số người → hệ thống chuyển bàn sang `occupied`, mở `TableHistory` và Tablet bàn (`table_01`) tự đồng bộ trong ≤ 4 giây để hiển thị lời chào khách hàng.
2. **Gọi món tại bàn, điều phối Bếp (KDS) & Thanh toán VietQR (UC-02):** Trên màn hình *Guest Tablet*, chọn món từ thực đơn còn hàng và bấm *Gọi món ngay* (`POST /api/order`) → màn hình *Bếp (KDS)* nhận đơn theo thứ tự FIFO và cập nhật tiến độ món (`pending → cooking → ready → served`) → khách mở tab *Bữa ăn & Thanh toán*, quét mã VietQR động và xác nhận thanh toán (`POST /api/order/:id/pay`) → hóa đơn chuyển `paid`, tự động đóng `TableHistory` và đưa bàn về `available`.
3. **Quản trị chuỗi, thực đơn & xem Dashboard doanh thu (UC-03):** Đăng nhập `admin` → thêm/chỉnh sửa chi nhánh, nhân sự hoặc tải ảnh món ăn (`/api/upload`) và cập nhật thực đơn (`/api/menu`) → mở màn hình *Dashboard* để xem KPI ngày, bảng so sánh chi nhánh, khung giờ cao điểm, top món bán chạy, cảnh báo vận hành và báo cáo doanh thu theo kỳ (`today`, `7days`, `month`, `year`).

## 5. Hướng phát triển Tuần 11–15

| Tuần | Mục tiêu | Đầu việc chính | Phụ trách (Mã TV) | Tiêu chí hoàn thành | Trạng thái |
|:---:|---|---|---|---|:---:|
| 11 | Chốt MVP & đồng bộ nộp bài | Rà soát toàn bộ 24 FR trên `lamsu-server` & `lamsu-app`, hoàn thiện báo cáo SRS/RTM, `submission.json` và dữ liệu mẫu synthetic | `173820_n50_tv1` | Hệ thống chạy trọn vẹn 3 kịch bản E2E, báo cáo & README đạt chuẩn CI | ✅ |
| 12 | Kiểm thử & tích hợp | Kiểm thử các API lõi (`auth`, `table`, `order`, `dashboard`), nạp dữ liệu demo 4 vai trò trên bản triển khai | `173820_n50_tv1` | Toàn bộ luồng chính chạy ổn định với tài khoản demo | ✅ |
| 13 | Bảo mật, hiệu năng & khảo sát | Rà soát phân quyền RBAC/IDOR, thu thập khảo sát ẩn danh người dùng (`n = 6`), đánh giá kết quả & phân tích cải tiến | `173820_n50_tv1` | 0 lỗi vượt quyền chéo chi nhánh, tổng hợp khảo sát & ưu tiên cải tiến | ✅ |
| 14 | Review chéo & code freeze | Chốt nhánh phát hành, bổ sung dữ liệu mẫu sẵn trên bản web live cho giảng viên và nhóm review chéo | `173820_n50_tv1` | Thầy & nhóm review đăng nhập trực tiếp được cả 4 vai trò | ✅ |
| 15 | Nghiệm thu & bảo vệ | Nộp PR hoàn chỉnh (`quan_ly_nha_hang_173820_n50`), nộp Phiếu đánh giá PDF trên Teams và chuẩn bị phản biện (`22–25/12`) | `173820_n50_tv1`, `173820_n50_tv2` | Bảo vệ và phản biện đạt yêu cầu | 🚧 |

## 6. Nhóm & tuân thủ

- **Mã nhóm:** `173820_n50` (Lớp `173820`, Nhóm `50`, Case study `CS-25`) · **Thành viên (mã ẩn danh — bảng đối chiếu MSSV đặt trong PDF nộp Teams):**
  - `173820_n50_tv1` — Phụ trách toàn bộ kiến trúc hệ thống, Backend API (`lamsu-server`), cơ sở dữ liệu MongoDB, ứng dụng Flutter (`lamsu-app`), triển khai, kiểm thử & tài liệu hóa
  - `173820_n50_tv2` — Thành viên đăng ký nhóm 50
- **Zero PII/PHI:** Xác nhận không ghi MSSV thật, email cá nhân hay thông tin nhạy cảm lên repo công khai; toàn bộ dữ liệu tài khoản demo, nhân sự, khách hàng và hóa đơn là dữ liệu giả lập (synthetic).
- **Công cụ AI đã dùng & phạm vi:** Sử dụng trợ lý AI hỗ trợ rà soát chuẩn hóa tài liệu kỹ thuật (SRS, ISO/IEC 25010, RTM), kiểm tra cấu trúc báo cáo và hỗ trợ gỡ lỗi triển khai; toàn bộ thiết kế nghiệp vụ, mã nguồn thực thi và kết quả kiểm chứng đều do nhóm tự kiểm tra và chịu trách nhiệm.
- **Dữ liệu lớn (>10MB):** Không sử dụng bộ dữ liệu lớn; toàn bộ báo cáo và mã nguồn đều nhỏ hơn 10 MB.

## Cấu trúc thư mục bài nộp

- `report/BaoCao_Tuan6.docx` — Báo cáo phân tích, thiết kế, FDD, Use Case, Activity Diagram, DFD 0–1, ISO 25010, RTM và dự thảo SRS (IEEE 830)
- `slides/Slide_Tuan6.pptx` — Slide thuyết trình tiến độ tuần 6
- `src/` — Mã nguồn / tài liệu kỹ thuật đi kèm
- `submission.json` — Thông tin định danh bài nộp của nhóm
