# CUSTOMER MANAGEMENT SYSTEM (CMS)
## Kế hoạch đồ án Lập trình mạng — 9 tuần | Nhóm 5 thành viên

> **Đề tài:** Xây dựng hệ thống quản lý khách hàng cho startup thương mại điện tử.  
> **Mô hình đề xuất:** Client–Server, giao tiếp qua TCP Socket.  
> **Thời gian:** 9 tuần kể từ ngày bắt đầu được nhóm thống nhất.  
> **Mốc ưu tiên:** Hoàn thành và nghiệm thu gói System Design trong **2 ngày đầu của Tuần 1**.  
> **Trạng thái:** Đề xuất kế hoạch; phạm vi và công nghệ được nhóm xác nhận tại mốc đầu tiên.

---

## 1. Tổng quan dự án

### 1.1. Bối cảnh

Một startup thương mại điện tử cần một hệ thống tập trung để nhân viên lưu trữ, tìm kiếm, cập nhật và theo dõi thông tin khách hàng. Thay vì quản lý dữ liệu rời rạc trên từng máy, nhiều nhân viên có thể sử dụng các ứng dụng Client để kết nối tới Server và thao tác trên cùng một nguồn dữ liệu.

### 1.2. Mục tiêu

- Xây dựng hệ thống quản lý thông tin khách hàng có khả năng hoạt động qua mạng.
- Cho phép nhiều Client kết nối tới Server đồng thời.
- Thiết kế giao thức trao đổi dữ liệu giữa Client và Server có cấu trúc rõ ràng.
- Tập trung quản lý dữ liệu, phân quyền người dùng và kiểm soát tính nhất quán.
- Vận dụng kiến thức môn Lập trình mạng: Socket, IP, Port, TCP, giao thức tầng ứng dụng, xử lý đa kết nối, truyền nhận dữ liệu và xử lý lỗi kết nối.
- Hoàn thành tài liệu thiết kế, mã nguồn, bộ kiểm thử, báo cáo và demo trong 9 tuần.

### 1.3. Đối tượng sử dụng

| Actor | Vai trò đề xuất |
|---|---|
| Administrator | Quản lý tài khoản nhân viên, phân quyền và theo dõi hoạt động hệ thống. |
| Staff | Quản lý hồ sơ khách hàng, tìm kiếm, cập nhật thông tin và ghi nhận lịch sử chăm sóc. |

**Lưu ý:** Khách hàng trong phạm vi hiện tại là đối tượng được quản lý, không phải người dùng trực tiếp của hệ thống. Nếu giảng viên yêu cầu cổng tự phục vụ cho khách hàng, cần bổ sung phạm vi và điều chỉnh tiến độ.

---

## 2. Phạm vi chức năng (Scope)

### 2.1. Functional Requirements (FR) — dự thảo

Các yêu cầu sau là điểm khởi đầu để nhóm xác nhận, chỉnh sửa và viết thành SRS ở Tuần 1.

| ID | Yêu cầu chức năng | Actor | Ưu tiên |
|---|---|---|---|
| FR-01 | Đăng nhập và đăng xuất. | Admin, Staff | Must |
| FR-02 | Kiểm tra quyền thực hiện chức năng tại Server. | Admin, Staff | Must |
| FR-03 | Tạo, xem, cập nhật thông tin khách hàng. | Admin, Staff | Must |
| FR-04 | Tìm kiếm và lọc khách hàng theo thông tin được phép. | Admin, Staff | Must |
| FR-05 | Chuyển khách hàng sang trạng thái ngừng hoạt động (soft delete), tránh mất lịch sử. | Admin | Must |
| FR-06 | Ghi nhận và xem lịch sử chăm sóc/tương tác với khách hàng. | Admin, Staff | Must |
| FR-07 | Quản lý tài khoản nhân viên và vai trò. | Admin | Must |
| FR-08 | Kết nối nhiều Client đồng thời, xử lý yêu cầu độc lập. | Hệ thống | Must |
| FR-09 | Hiển thị trạng thái kết nối và thông báo lỗi rõ ràng. | Admin, Staff | Must |
| FR-10 | Thống kê khách hàng theo trạng thái hoặc thời gian tạo. | Admin | Should |
| FR-11 | Tra cứu lịch sử đơn hàng mẫu được nhập sẵn hoặc liên kết từ nguồn dữ liệu đã thống nhất. | Admin, Staff | Should |
| FR-12 | Xuất danh sách khách hàng ra CSV, có kiểm tra quyền. | Admin | Could |

### 2.2. Non-functional Requirements (NFR) — tiêu chí đề xuất

Các ngưỡng dưới đây phục vụ kiểm thử đồ án, **chưa phải cam kết hiệu năng**. Nhóm cần xác nhận theo thiết bị và điều kiện mạng tại Tuần 1.

| ID | Nhóm yêu cầu | Tiêu chí nghiệm thu đề xuất |
|---|---|---|
| NFR-01 | Khả năng kết nối | Tối thiểu 5 Client đồng thời thao tác trên một Server trong mạng LAN. |
| NFR-02 | Hiệu năng | Ít nhất 95% yêu cầu tra cứu hoàn thành trong 2 giây với 5 Client và bộ dữ liệu thử 1.000 khách hàng trên LAN. |
| NFR-03 | Bảo mật | Không lưu mật khẩu dạng văn bản thuần; xác thực và phân quyền tại Server; không ghi mật khẩu/token vào log. Dùng dữ liệu giả khi thử nghiệm chưa có kênh mã hóa. |
| NFR-04 | Toàn vẹn dữ liệu | Ràng buộc PK/FK, kiểm tra dữ liệu đầu vào, giao dịch cho thao tác nhiều bước; không để dữ liệu cập nhật dở dang. |
| NFR-05 | Tin cậy | Server xử lý lỗi từ một Client mà không làm mất kết nối của các Client khác; không crash với thông điệp sai định dạng. |
| NFR-06 | Khả năng phục hồi | Client hiển thị mất kết nối, cho phép kết nối và đăng nhập lại; không tự gửi lại thao tác ghi khi chưa biết kết quả. |
| NFR-07 | Bảo trì | Module rõ trách nhiệm, thống nhất naming convention; hướng dẫn cài đặt và chạy dự án trên máy khác. |
| NFR-08 | Khả năng sử dụng | Nhân viên thực hiện được luồng đăng nhập → tìm khách hàng → cập nhật → xem kết quả bằng giao diện Client. |

### 2.3. Ngoài phạm vi (Out of scope)

- Website bán hàng và ứng dụng mua hàng cho người tiêu dùng.
- Thanh toán trực tuyến, cổng thanh toán và xử lý dữ liệu thẻ.
- Quản lý kho, vận chuyển hoặc ERP hoàn chỉnh.
- Hệ thống gợi ý sản phẩm bằng AI.
- Triển khai sản xuất với dữ liệu khách hàng thật.

Phiên bản MVP chỉ cần đáp ứng FR-01 đến FR-09. Chức năng Should/Could chỉ được triển khai khi MVP ổn định.

---

## 3. Kiến trúc hệ thống đề xuất

### 3.1. Mô hình Client–Server

```mermaid
flowchart LR
    C1["Admin Client"] <-->|"TCP Socket"| S["Application Server"]
    C2["Staff Client 1"] <-->|"TCP Socket"| S
    C3["Staff Client 2"] <-->|"TCP Socket"| S
    S --> A["Authentication & Authorization"]
    S --> B["Business Logic"]
    B --> D["Data Access Layer"]
    D <--> DB[("Database")]
    S --> L["System Logging"]
```

- **Client:** Nhận thao tác người dùng, gửi Request, nhận Response và hiển thị kết quả.
- **Server:** Lắng nghe tại IP/Port cấu hình, xử lý nhiều kết nối, xác thực, phân quyền, thực thi nghiệp vụ.
- **Database:** Lưu trữ tập trung; Client không kết nối trực tiếp đến Database.
- **Network protocol:** TCP, có quy tắc đóng khung thông điệp (message framing) và xử lý lỗi.

### 3.2. Công nghệ dự kiến

| Thành phần | Phương án đề xuất |
|---|---|
| Ngôn ngữ | C#/.NET (hoặc Java/Python nếu đúng yêu cầu của giảng viên và năng lực nhóm) |
| Network | TCP Socket; đa kết nối bằng cơ chế bất đồng bộ hoặc mô hình concurrent phù hợp |
| Giao thức tầng ứng dụng | JSON UTF-8 theo cấu trúc Request/Response |
| Message framing | Header 4 byte chứa độ dài payload theo network byte order, sau đó là JSON payload |
| Database | SQL Server hoặc SQLite cho MVP; thống nhất tại Tuần 1 |
| Giao diện Client | Desktop GUI phù hợp ngôn ngữ đã chọn; Console Client để kiểm thử socket ban đầu |
| Version control | Git và GitHub |
| Thiết kế | Mermaid / draw.io / công cụ UML |
| Test | Unit test, integration test, multi-client test, manual test |
| Môi trường demo | Localhost, sau đó ít nhất 2 máy trong LAN |

**Quyết định bắt buộc ở Tuần 1:** Chọn 1 ngôn ngữ chính, 1 DBMS, loại GUI, giới hạn phạm vi, cơ chế quản lý session và quy tắc giao thức. Không chia nhóm theo nhiều ngôn ngữ nếu chưa có lý do kỹ thuật rõ ràng.

### 3.3. Giao thức ứng dụng sơ bộ

Ví dụ Request:

```json
{
  "version": "1.0",
  "requestId": "req-001",
  "action": "GET_CUSTOMER",
  "token": "<session-token>",
  "data": {
    "customerId": "CUS001"
  }
}
```

Ví dụ Response:

```json
{
  "version": "1.0",
  "requestId": "req-001",
  "success": true,
  "code": "OK",
  "message": "Customer found",
  "data": {
    "customerId": "CUS001",
    "fullName": "Nguyen Van A"
  }
}
```

Quy ước cần đặc tả trong `docs/design/protocol.md`:

- Danh sách action: LOGIN, LOGOUT, LIST_CUSTOMERS, GET_CUSTOMER, CREATE_CUSTOMER, UPDATE_CUSTOMER, DEACTIVATE_CUSTOMER, ADD_INTERACTION, LIST_INTERACTIONS, và action quản lý tài khoản.
- Schema Request/Response, trường bắt buộc, kiểu dữ liệu và error code.
- Giới hạn kích thước thông điệp, timeout, ngắt kết nối và quy tắc session.
- TCP là luồng byte: Server/Client phải đọc đủ header và đủ payload; không giả sử một lần receive là một thông điệp.
- Xử lý nhiều Request và nhiều Client; dùng requestId để đối chiếu phản hồi.
- Khi cập nhật đồng thời cùng một hồ sơ, kiểm tra phiên bản dữ liệu hoặc áp dụng cơ chế kiểm soát xung đột đã thống nhất.
- Không truyền dữ liệu khách hàng thật hoặc mật khẩu thật qua TCP không mã hóa. Nếu mở rộng ngoài môi trường demo, phải triển khai TLS và kiểm thử bảo mật trước.

### 3.4. Mô hình dữ liệu ban đầu

| Entity | Dữ liệu chính |
|---|---|
| Users | UserID, Username, PasswordHash, RoleID, Status |
| Roles | RoleID, RoleName |
| Customers | CustomerID, FullName, Email, Phone, Status, CreatedAt, UpdatedAt, Version |
| Interactions | InteractionID, CustomerID, UserID, Type, Note, CreatedAt |
| AuditLogs | LogID, UserID, Action, TargetID, CreatedAt |
| Orders (tùy chọn) | OrderID, CustomerID, OrderDate, TotalAmount, Status |

Quan hệ dự kiến: Roles 1-N Users; Customers 1-N Interactions; Users 1-N Interactions; Users 1-N AuditLogs; Customers 1-N Orders (nếu triển khai). Kiểu dữ liệu, khóa, ràng buộc và quy tắc duy nhất của email/số điện thoại sẽ được xác nhận khi thiết kế ERD.

---

## 4. Tổ chức nhóm — 5 thành viên

Thay TV1–TV5 bằng tên thành viên thực tế tại buổi kick-off.

| Mã | Vai trò chính | Trách nhiệm |
|---|---|---|
| TV1 | Leader / System Architect | Quản lý phạm vi, timeline, kiến trúc, chốt SRS, phân công, review PR, integration và nghiệm thu. |
| TV2 | Network / Server Developer | TCP Socket, giao thức truyền nhận, xử lý đồng thời, kết nối/session và lỗi mạng. |
| TV3 | Backend / Database Developer | ERD, schema, nghiệp vụ CRUD, data access, toàn vẹn dữ liệu và truy vấn. |
| TV4 | Client / UI Developer | Giao diện, client socket module, luồng thao tác, hiển thị dữ liệu và lỗi. |
| TV5 | BA / QA / Documentation | Thu thập yêu cầu, SRS, use case, test plan, kiểm thử, theo dõi bug và tài liệu. |

Mỗi thành viên phải có công việc phát triển/kiểm thử rõ ràng; role chính không có nghĩa là họ chỉ làm một loại công việc. Leader chịu trách nhiệm cuối về tích hợp và phạm vi.

---

## 5. TUẦN 1 — SYSTEM DESIGN (DEADLINE 2 NGÀY)

### 5.1. Mục tiêu cần đạt

Trong **D1–D2**, không ưu tiên viết chức năng sản phẩm. Nhóm cần thống nhất bài toán, xác định yêu cầu, tạo SRS và **chốt thông tin đầu vào, danh sách và người phụ trách các diagram cần thiết** để các tuần sau triển khai đồng bộ.

- D1 = ngày bắt đầu thực tế nhóm thống nhất (không mặc định ngày trên lịch).
- D2 = ngày tiếp theo.
- Deadline nội bộ đề xuất: 18:00 D2; leader có thể thay đổi giờ.
- Phần còn lại của Tuần 1 là thời gian dự phòng sửa tài liệu/hoàn thiện diagram theo nội dung đã duyệt, không kéo dài deadline quyết định System Design.

### 5.2. Phân công chi tiết trong 2 ngày

| Người phụ trách | D1 — Phân tích và xây dựng bản nháp | D2 — Hoàn thiện và nghiệm thu |
|---|---|---|
| **TV1 — Leader** | Kick-off; chốt problem statement, MVP, actor, mục tiêu; phân công; tổng hợp các quyết định kỹ thuật còn mở. | Review toàn bộ SRS, duyệt scope, kiến trúc, công nghệ và diagram; xử lý bất đồng; công bố baseline v1.0. |
| **TV2 — Network** | Xác định mô hình Client–Server, yêu cầu TCP, IP/Port, multi-client, timeout, error handling và bảo mật kết nối. | Chốt request/response, framing, trạng thái kết nối/session; lập bản nháp architecture và sequence luồng mạng; cập nhật NFR. |
| **TV3 — Database** | Xác định entity, thuộc tính, quan hệ, dữ liệu cần lưu và quy tắc nghiệp vụ. | Chốt ERD đầu vào, PK/FK, ràng buộc, xử lý trùng và xung đột cập nhật; đề xuất DBMS; review SRS phần data. |
| **TV4 — Client** | Xác định actor journey, màn hình, thao tác và dữ liệu đầu vào/đầu ra của từng luồng. | Chốt screen list, phác thảo wireflow; thống nhất activity/sequence với TV2 và các chức năng với TV5. |
| **TV5 — BA/QA** | Soạn SRS skeleton; tổng hợp FR/NFR, business rules, use case và acceptance criteria; tạo backlog. | Hoàn thiện SRS v1.0, use case list/specification trọng yếu, ma trận FR–use case–test, danh sách câu hỏi còn mở, biên bản review. |

### 5.3. Tiến độ theo milestone

| Thời điểm đề xuất | Kết quả bắt buộc | Người duyệt |
|---|---|---|
| D1 — đầu ngày | Kick-off: thống nhất đề tài, mục tiêu, vai trò và cách làm việc. | TV1 |
| D1 — cuối buổi sáng | Chốt actor dự thảo, nghiệp vụ, phạm vi MVP và ưu tiên Must/Should/Could. | TV1 + nhóm |
| D1 — cuối ngày | SRS v0.1, FR/NFR, entity list, kiến trúc và luồng use case bản nháp; open issues. | TV1 |
| D2 — đầu ngày | Peer review chéo giữa Network, Database, Client và BA/QA. | Cả nhóm |
| D2 — trước 16:00 | SRS v0.9; diagram briefs; sơ đồ cốt lõi bản nháp; cập nhật yêu cầu chưa rõ. | TV1 |
| D2 — trước 18:00 | SRS v1.0 đã duyệt; danh sách diagram và nội dung cốt lõi được chốt; quyết định công nghệ và backlog. | TV1 + xác nhận cả nhóm |

### 5.4. SRS (Software Requirements Specification) — cấu trúc bắt buộc

Tạo file `docs/SRS.md` với các nội dung sau:

1. **Introduction:** mục đích, phạm vi, đối tượng đọc, thuật ngữ.
2. **Overall Description:** bối cảnh, actor, đặc điểm hệ thống, môi trường vận hành, giả định và ràng buộc.
3. **Functional Requirements:** ID, mô tả, actor, điều kiện trước, kết quả, ưu tiên, tiêu chí chấp nhận.
4. **Non-functional Requirements:** kết nối, hiệu năng, bảo mật, độ tin cậy, toàn vẹn dữ liệu, khả năng bảo trì.
5. **External Interface Requirements:** giao diện Client, interface Client–Server và Database.
6. **Data Requirements & Business Rules:** entity, quy tắc xác thực, dữ liệu bắt buộc, trùng lặp và phân quyền.
7. **Use Cases:** danh sách use case; mô tả luồng chính, luồng thay thế và ngoại lệ cho các use case trọng yếu.
8. **Acceptance Criteria & Traceability:** liên kết requirement, use case, diagram và test case.
9. **Out of Scope / Open Issues / Approval:** phạm vi loại trừ, vấn đề còn mở, người duyệt và lịch sử thay đổi.

Ví dụ tiêu chí chấp nhận:

| Requirement | Given / When / Then |
|---|---|
| FR-01 | Given tài khoản hợp lệ, When người dùng đăng nhập, Then Server xác thực và trả session hợp lệ cùng quyền sử dụng. |
| FR-03 | Given Staff đã đăng nhập, When gửi hồ sơ khách hàng hợp lệ, Then Server lưu thành công và trả kết quả cho Client. |
| FR-02 | Given Staff không có quyền vô hiệu tài khoản, When gửi Request quản trị, Then Server từ chối và không thay đổi dữ liệu. |
| FR-08 | Given 5 Client đã kết nối, When cùng gửi yêu cầu tra cứu, Then Server xử lý và trả phản hồi tương ứng mà không mất kết nối bất thường. |

### 5.5. Danh sách diagram cần chốt

Tất cả sơ đồ phải thống nhất với SRS; không vẽ riêng theo giả định của từng thành viên.

| Diagram | Thông tin phải chốt trong 2 ngày | Owner | Trạng thái yêu cầu D2 |
|---|---|---|---|
| Use Case Diagram | Actor, boundary, use case và quan hệ include/extend nếu thực sự cần. | TV5 | Bản nháp + chốt nội dung |
| System Context Diagram / Context DFD | Hệ thống, đối tượng bên ngoài và luồng dữ liệu vào/ra. | TV1 | Bản nháp + chốt nội dung |
| DFD Level 1 | Tiến trình nghiệp vụ, kho dữ liệu, luồng dữ liệu; cân bằng với Context DFD. | TV5 + TV3 | Chốt nội dung |
| System Architecture Diagram | Client, Server, Database, module, trách nhiệm, TCP connection. | TV1 + TV2 | Bản nháp + chốt nội dung |
| ERD | Entity, thuộc tính, PK/FK, cardinality, optionality, ràng buộc nghiệp vụ. | TV3 | Bản nháp + chốt nội dung |
| Sequence Diagram | Luồng Login, Search Customer, Update Customer; mất kết nối/lỗi quyền/xung đột. | TV2 + TV4 | Bản nháp luồng chính + chốt nội dung |
| Activity Diagram | Quy trình thêm/cập nhật khách hàng, kiểm tra dữ liệu, nhánh lỗi. | TV4 | Chốt nội dung |
| Class Diagram | Domain class, service, repository, network handler, client module và quan hệ. | TV1 + TV3 | Chốt module/class dự kiến |
| Deployment Diagram | Thiết bị Client, máy Server, DB host, cổng và môi trường LAN. | TV2 | Chốt nội dung |

**Mức độ hoàn thiện:** D2 yêu cầu các bản nháp được ghi rõ trong bảng và chốt thông tin cho mọi diagram. Các sơ đồ chi tiết còn lại được hoàn thiện trong thời gian dự phòng Tuần 1 hoặc trước khi kết thúc Tuần 2; chưa cần thiết kế ở mức mã nguồn trong D1–D2.

### 5.6. Deliverables — cuối D2

| File | Owner | Review |
|---|---|---|
| `README.md` — kế hoạch và quy ước dự án | TV1 | Cả nhóm |
| `docs/SRS.md` — SRS v1.0 | TV5 + TV1 | TV2, TV3, TV4 |
| `docs/design/architecture.md` — kiến trúc sơ bộ | TV1 + TV2 | TV3, TV4 |
| `docs/design/protocol.md` — contract nháp đã thống nhất | TV2 | TV1, TV4 |
| `docs/design/data-model.md` — ERD/data dictionary sơ bộ | TV3 | TV1, TV5 |
| `docs/design/ui-flow.md` — danh sách màn hình và wireflow | TV4 | TV5, TV2 |
| `docs/diagrams/diagram-register.md` — danh mục sơ đồ, input, owner, trạng thái và bản nháp tương ứng | TV5 | TV1 |
| `docs/test/traceability.md` — ma trận FR/NFR ↔ use case/test dự kiến | TV5 | TV1 |
| `docs/decisions/kickoff.md` — scope, công nghệ, quyết định và open issues | TV1 | Cả nhóm |
| GitHub Issues / Project backlog — tasks và milestone | TV1 + TV5 | Cả nhóm |

### 5.7. Checklist nghiệm thu D2

- [ ] Xác định bài toán, mục tiêu, actor và stakeholder.
- [ ] Phạm vi MVP, ưu tiên và ngoài phạm vi đã được thống nhất.
- [ ] SRS v1.0 có đầy đủ FR/NFR, ID, điều kiện, tiêu chí chấp nhận và quy tắc nghiệp vụ chủ yếu.
- [ ] Kiến trúc Client–Server, stack chính, DBMS và GUI được lựa chọn.
- [ ] Mọi diagram trong danh mục có input, owner và trạng thái.
- [ ] Có bản nháp Use Case, Context, Architecture, ERD và Sequence luồng chính.
- [ ] Thống nhất framing, format Request/Response, session và error handling ở mức contract sơ bộ.
- [ ] Có backlog 9 tuần, người chịu trách nhiệm từng nhóm công việc và dependency.
- [ ] Tất cả thành viên đã đọc và phản hồi SRS.
- [ ] Các vấn đề còn mở có owner, hạn xử lý; không còn vấn đề chặn MVP chưa được quyết định.
- [ ] Leader duyệt và tạo baseline `system-design-v1.0` trên GitHub (tag sau khi merge tài liệu).

Nếu một yêu cầu Must chưa rõ hoặc contract giữa các module chưa thống nhất, **không coi mốc System Design là hoàn thành** chỉ vì đã có tài liệu.

---

## 6. ROADMAP 9 TUẦN

### 6.1. Tổng quan

| Tuần | Giai đoạn | Kết quả chính / milestone |
|---|---|---|
| 1 | System Design | D2: SRS v1.0 và chốt diagram; cuối tuần xử lý phản hồi. |
| 2 | Detailed Design & Environment | Diagram chi tiết, schema, protocol v1.0, repo skeleton, kết nối Client–Server thử nghiệm. |
| 3 | Network Core & Authentication | TCP đa kết nối, message framing, xử lý lỗi, đăng nhập và phân quyền. |
| 4 | Customer Module | CRUD (soft delete), search/filter, giao diện quản lý khách hàng. |
| 5 | Interaction & User Management | Lịch sử chăm sóc, quản lý tài khoản, kiểm soát đồng thời; MVP feature-complete. |
| 6 | Integration & Reliability | Tích hợp Client–Server–DB, recovery, xử lý lỗi, bug fixing; MVP end-to-end ổn định. |
| 7 | Testing & Optimization | Kiểm thử chức năng, nhiều máy/Client, tính nhất quán, thời gian đáp ứng và quyền truy cập. |
| 8 | Release Candidate & Documentation | Hoàn thiện báo cáo, hướng dẫn chạy, demo; chỉ thêm tính năng Should/Could khi đủ điều kiện. |
| 9 | Final Validation & Presentation | Regression test, release, demo liên máy, thuyết trình và bảo vệ đồ án. |

### 6.2. Timeline theo thành viên

| Tuần | TV1 — Lead | TV2 — Network | TV3 — DB/Backend | TV4 — Client/UI | TV5 — BA/QA |
|---|---|---|---|---|---|
| 1 | Duyệt scope/SRS | Network design | Data model | UI flow | SRS & diagram register |
| 2 | Kiến trúc chi tiết/repo | Socket PoC, contract | SQL schema, seed | Client PoC, wireframe | Review design/test cases |
| 3 | Review, ghép auth | TCP concurrent/session | User/role repository, auth nghiệp vụ | Login/logout GUI | Test auth, malformed request, multi-client |
| 4 | Review MVP | Route/dispatch CRUD | Customer CRUD/search | Màn hình khách hàng | Test CRUD, quyền, validation |
| 5 | Chốt feature freeze | Error/session, request correlation | Interactions, account admin, concurrency | Màn hình interactions/admin | Test tích hợp, audit |
| 6 | Điều phối integration | Timeout/disconnect/reconnect | Transaction, conflict, data fixes | Xử lý trạng thái mạng, UI fixes | E2E test, bug triage |
| 7 | Review kết quả/NFR | Stress & network fixes | Test data integrity, query tuning | GUI usability fixes | Test report & regression |
| 8 | Release candidate/report | Đóng gói, cấu hình Server | Seed/backup, tài liệu DB | Hoàn thiện UI, client build | Manual, demo script, UAT |
| 9 | Release & bảo vệ | Demo mạng/LAN | Demo dữ liệu và nghiệp vụ | Demo luồng sử dụng | Regression, tổng hợp minh chứng |

### 6.3. Công việc, đầu ra và điều kiện chuyển giai đoạn

#### Tuần 2 — Detailed Design & Environment Setup

- Hoàn thiện các diagram theo danh mục ở Tuần 1.
- Chốt protocol v1.0, data dictionary, cấu trúc module, schema SQL và dữ liệu giả.
- Thiết lập repository, cấu hình môi trường, file cấu hình mẫu, .gitignore.
- Tạo Console Client và Server tối giản có thể gửi/nhận một message TCP theo framing đã thống nhất.
- Viết test cho encode/decode và xử lý message bị chia nhỏ/gộp.

**Đầu ra:** diagram hoàn chỉnh, protocol v1.0, schema.sql, seed.sql, repo skeleton và TCP proof-of-concept.

**Gate:** Thành viên khác có thể clone repo và chạy PoC theo hướng dẫn.

#### Tuần 3 — Network Core & Authentication

- Server lắng nghe cổng cấu hình, chấp nhận nhiều kết nối đồng thời.
- Xây dựng serializer, framing decoder, request router và error response.
- Hoàn thiện xác thực, quản lý session, role và kiểm tra quyền tại Server.
- Tích hợp giao diện đăng nhập/đăng xuất với Server.
- Kiểm thử request thiếu trường, sai JSON, payload quá lớn, ngắt kết nối.

**Đầu ra:** Network Core, Login module, account/role schema và test report.

**Gate:** Ít nhất 2 Client thử nghiệm đăng nhập độc lập; request trái quyền bị từ chối.

#### Tuần 4 — Customer Management Module

- Implement Create/Read/Update/Deactivate theo quyền.
- Kiểm tra input, quy tắc dữ liệu trùng, dữ liệu bắt buộc.
- Tìm kiếm và lọc danh sách; sử dụng truy vấn tham số hóa.
- Kết nối form Client, hiển thị thành công/lỗi từ Server.

**Đầu ra:** Customer module hoạt động qua TCP từ Client tới Database.

**Gate:** Một Client cập nhật dữ liệu thành công, Client khác tra cứu và thấy dữ liệu mới; thao tác trái quyền không thay đổi DB.

#### Tuần 5 — Interaction & Account Management

- Ghi nhận lịch sử chăm sóc khách hàng.
- Admin quản lý tài khoản nhân viên và trạng thái/vai trò.
- Ghi log nghiệp vụ tối thiểu, kiểm tra truy cập và cập nhật đồng thời.
- Hoàn thiện chức năng Must và đóng băng phạm vi MVP.

**Đầu ra:** MVP feature-complete; FR-01–FR-09 có đường triển khai và test cơ bản.

**Gate:** Không còn chức năng Must chưa được triển khai; phần mở rộng chưa được đưa vào MVP.

#### Tuần 6 — Integration & Reliability

- Tích hợp toàn bộ Client, Server, Database.
- Xử lý timeout, mất kết nối, đăng nhập lại và lỗi nghiệp vụ.
- Kiểm tra tình huống update đồng thời cùng hồ sơ; thông báo xung đột.
- Test toàn bộ luồng thao tác và triage lỗi hàng ngày.

**Đầu ra:** Bản tích hợp ổn định, bug list và kết quả kiểm thử E2E.

**Gate:** Các luồng Must chạy xuyên suốt và không còn lỗi nghiêm trọng chặn thao tác.

#### Tuần 7 — Testing & Optimization

- Unit test, integration test, system test, regression test.
- Kiểm thử LAN ít nhất 2 máy vật lý nếu có điều kiện và 5 Client kết nối đồng thời.
- Dùng dữ liệu giả khoảng 1.000 hồ sơ để đo hiệu năng theo NFR đã duyệt.
- Kiểm thử phân quyền, validation, malformed frame và DB consistency.
- Ghi rõ môi trường test, dữ liệu, kết quả thực tế và giới hạn phép đo.

**Đầu ra:** Test cases, test report, log kiểm thử và danh sách bug đã xử lý.

**Gate:** 100% test Must pass; NFR đạt ngưỡng đã duyệt hoặc có ngoại lệ được leader ghi nhận, giải thích và thống nhất với nhóm.

#### Tuần 8 — Release Candidate & Documentation

- Ưu tiên sửa lỗi và đóng gói phiên bản có thể chạy lại trên máy khác.
- Chỉ triển khai FR-10–FR-12 theo thời gian còn lại nếu MVP và test bắt buộc đã đạt.
- Hoàn thiện SRS, diagram as-built, hướng dẫn cài đặt, hướng dẫn sử dụng, báo cáo và slide/demo outline.
- Chuẩn bị dữ liệu demo giả, cấu hình IP/Port, phương án demo localhost dự phòng.

**Đầu ra:** Release Candidate, tài liệu đầy đủ, demo script và bộ dữ liệu mẫu.

**Gate:** Một thành viên không phải người viết module có thể thiết lập và chạy hệ thống bằng tài liệu.

#### Tuần 9 — Final Validation, Demo & Defense

- Không thêm chức năng mới; chỉ sửa lỗi chặn release.
- Regression test bản cuối; xác nhận file release và hướng dẫn.
- Demo kết nối giữa hai thiết bị, nhiều Client, CRUD, lịch sử chăm sóc, phân quyền và lỗi kết nối.
- Thuyết trình, phân chia nội dung bảo vệ và chạy thử trước buổi nộp.
- Tag `v1.0.0`, lưu báo cáo cuối và tổng kết đóng góp của từng thành viên.

**Đầu ra:** Mã nguồn final, release, báo cáo, sơ đồ, test report và demo.

**Gate:** Leader xác nhận checklist bàn giao, không còn lỗi blocker/critical đã biết, bản final có thể tái chạy.

---

## 7. Cấu trúc repository đề xuất

```text
customer-management-system/
├── README.md
├── .gitignore
├── .env.example
├── docs/
│   ├── SRS.md
│   ├── design/
│   │   ├── architecture.md
│   │   ├── protocol.md
│   │   ├── data-model.md
│   │   └── ui-flow.md
│   ├── diagrams/
│   │   ├── diagram-register.md
│   │   ├── use-case/
│   │   ├── dfd/
│   │   ├── erd/
│   │   ├── sequence/
│   │   ├── activity/
│   │   ├── class/
│   │   ├── architecture/
│   │   └── deployment/
│   ├── decisions/
│   │   └── kickoff.md
│   ├── test/
│   │   ├── traceability.md
│   │   ├── test-plan.md
│   │   └── test-report.md
│   └── demo-guide.md
├── src/
│   ├── client/
│   ├── server/
│   └── shared/
├── database/
│   ├── schema.sql
│   └── seed.sql
└── tests/
    ├── unit/
    ├── integration/
    └── network/
```

Cấu trúc trên là template dự kiến, có thể điều chỉnh theo framework đã chọn. Không commit file chứa mật khẩu, token, thông tin kết nối bí mật hoặc dữ liệu khách hàng thật.

---

## 8. Quy trình quản lý công việc và GitHub

### 8.1. Git flow nhẹ

- `main`: bản ổn định, đã review.
- `develop`: nhánh tích hợp.
- `feature/<issue-id>-<name>`: nhánh tính năng.
- `fix/<issue-id>-<name>`: nhánh sửa lỗi.
- `docs/<issue-id>-<name>`: nhánh tài liệu.

Ví dụ:

```text
feature/15-tcp-framing
feature/28-customer-search
docs/03-srs
fix/42-client-timeout
```

Quy trình: tạo Issue → giao owner và deadline → tạo branch → commit → mở Pull Request → review → test → merge `develop` → kiểm thử tích hợp → merge `main` khi đạt milestone.

PR cần tối thiểu một người review không phải tác giả; thay đổi protocol/schema phải có thêm review của module liên quan. Leader duyệt các mốc release và thay đổi phạm vi.

### 8.2. Mẫu GitHub Issue

```text
Title: [W03][Network] Implement TCP message framing
Owner: TV2
Requirement: FR-08, NFR-05
Deadline: Cuối tuần 3
Dependency: protocol.md v1.0
Acceptance Criteria:
- Đọc đủ header 4 byte và payload.
- Hỗ trợ frame bị chia nhỏ hoặc nhiều frame liên tiếp.
- Từ chối độ dài vượt giới hạn.
- Có test và tài liệu cập nhật.
```

### 8.3. Project board

```text
Backlog → Ready → In Progress → In Review → Testing → Done
```

- Mỗi Issue có owner, milestone, priority, dependency, acceptance criteria.
- Họp ngắn định kỳ 2 lần/tuần (đầu và cuối tuần); hằng ngày cập nhật bất đồng bộ khi có thay đổi hoặc blocker.
- Blocker quá 24 giờ phải báo Leader để sắp xếp hỗ trợ.
- Tuần 1 có checkpoint riêng cuối D1 và trước deadline D2.
- Thay đổi requirement sau D2 phải có Issue, đánh giá ảnh hưởng tới timeline, diagram, protocol, test và phê duyệt trước khi code.

### 8.4. Definition of Done (DoD)

- [ ] Đáp ứng acceptance criteria và requirement tương ứng.
- [ ] Code/tài liệu đã hoàn thành, không chứa thông tin bí mật.
- [ ] Có kiểm thử phù hợp và minh chứng kết quả.
- [ ] Không làm hỏng module khác hoặc thay đổi contract ngoài quy trình.
- [ ] Pull Request đã review, merge và cập nhật trạng thái Issue.
- [ ] Diagram/SRS/API contract được cập nhật nếu có thay đổi đã duyệt.

---

## 9. Rủi ro và phương án xử lý

| Rủi ro | Mức | Phương án | Owner |
|---|---|---|---|
| Phạm vi quá rộng | Cao | Giữ MVP, chốt Must/Should/Could, đóng băng feature cuối Tuần 5. | TV1 |
| Client–Server không tương thích format | Cao | Chốt protocol trước khi code, shared model, contract tests. | TV2 + TV4 |
| TCP đọc thiếu/gộp thông điệp | Cao | Loop đọc đúng số byte, giới hạn frame, test fragmentation/coalescing. | TV2 |
| Nhiều Client cập nhật cùng hồ sơ | Cao | Version check/transaction, trả conflict, không ghi đè im lặng. | TV3 |
| Phân quyền chỉ kiểm tra tại GUI | Cao | Kiểm tra session, role và quyền ở Server cho mọi action. | TV2 + TV3 |
| Lộ dữ liệu hoặc bí mật | Cao | Dùng dữ liệu giả, hash mật khẩu, cấu hình bí mật ngoài Git, kiểm tra log; TLS trước dùng dữ liệu thật. | Cả nhóm |
| Không kết nối được qua LAN | Trung bình | Kiểm tra IP/Port/firewall được phép, test sớm từ Tuần 2–3; có demo localhost dự phòng. | TV2 |
| Chậm tích hợp hoặc thành viên trễ | Cao | Tích hợp theo tuần, chia task nhỏ, review sớm, báo blocker 24h. | TV1 |
| Không đủ thời gian kiểm thử | Cao | TV5 soạn test từ Tuần 1, test mỗi milestone, giữ Tuần 9 không thêm feature. | TV5 |

---

## 10. Kịch bản demo cuối kỳ

1. Khởi động Database đã seed dữ liệu giả và Server.
2. Kết nối Client A và Client B trên các thiết bị trong LAN (có thể bổ sung Client thử tải).
3. Đăng nhập Admin và Staff; chứng minh Server xử lý đồng thời.
4. Staff tạo và tra cứu khách hàng; ghi nhận một tương tác chăm sóc.
5. Staff cập nhật hồ sơ; Client còn lại tra cứu dữ liệu mới.
6. Thử thao tác quản trị trái quyền bằng Staff, Server trả lỗi phù hợp.
7. Mô phỏng ngắt kết nối một Client, xác minh Client khác vẫn hoạt động, sau đó kết nối lại.
8. Trình bày mô hình kiến trúc, framing TCP, dữ liệu tập trung, kết quả test và giới hạn hệ thống.

Không sử dụng dữ liệu khách hàng thật trong demo. Không tuyên bố đạt hiệu năng hoặc bảo mật sản xuất nếu chưa có kiểm chứng.

---

## 11. Bàn giao cuối kỳ

- [ ] README và hướng dẫn chạy Server/Client từ máy khác.
- [ ] SRS final và tất cả diagram đã cập nhật theo triển khai thực tế.
- [ ] Source code Client, Server, thư viện dùng chung.
- [ ] Database schema, seed data giả và hướng dẫn thiết lập.
- [ ] Test plan, test report và minh chứng multi-client/LAN.
- [ ] Báo cáo đồ án, slide hoặc outline bảo vệ và demo script.
- [ ] Release tag, danh sách chức năng hoàn thành/chưa hoàn thành và hạn chế đã biết.
- [ ] Bảng đóng góp của 5 thành viên có liên kết Issue/PR.

---

## 12. Quyết định nhóm cần xác nhận tại Kick-off

- [ ] Yêu cầu bắt buộc của giảng viên: ngôn ngữ, DBMS, GUI, diagram, số Client và hình thức nộp.
- [ ] Tên chính thức của hệ thống.
- [ ] Ngày bắt đầu D1 và giờ deadline cụ thể D2.
- [ ] Chốt C#/.NET hoặc stack thay thế.
- [ ] Chốt DBMS, kiểu ứng dụng Client và cấu hình test.
- [ ] Chốt danh sách chức năng Must và ranh giới của hệ thống.
- [ ] Chốt tên 5 thành viên theo vai trò TV1–TV5.
- [ ] Chốt người duyệt tài liệu, quyền trên repo và cách báo blocker.

**Nguyên tắc dự án:** Thiết kế trước → thống nhất contract → phát triển theo module → tích hợp sớm → kiểm thử xuyên suốt.

