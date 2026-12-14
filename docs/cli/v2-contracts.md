# Hợp đồng transport API v2

Tài liệu này ghi lại adapter v2 và phạm vi các route còn lại. CLI mặc định v2 khi chưa có session; xem [thứ tự chọn version](api-versions.md) và quy tắc tương thích session cũ. Module transport không tự dò phiên bản, refresh session hoặc diễn giải JSON response.

Hợp đồng đã được đồng bộ theo APK **2.0.7/build 32** (lượt nghiệm thu ngày 18/11/2026 tại [báo cáo build 32](../discovery/build32-verification.md)) và cập nhật tiếp theo APK **2.0.9/build 34** (chỉ phân tích tĩnh, **chưa kiểm chứng live**). Nguồn `module_599.js` bên dưới thuộc build 31. Ma trận route ghi rõ những query, endpoint và luồng phiên đã đổi.

## Transport và operation đã hỗ trợ

`myfap.v2.request()` trả về `requests.Response` nguyên bản. Lớp gọi phía trên chịu trách nhiệm chạy `read_response`, phân loại `401` và quyết định retry. Transport chỉ dựng request, kiểm tra tham số và che lỗi mạng khỏi thông tin credential.

| Operation | Version/account/capability | Method/path | Query | JSON body | Credential ký/Bearer | Header campus | Loại/retry | Nguồn APK |
|---|---|---|---|---|---|---|---|---|
| `GetAllActiveCampus` | v2/public/bootstrap | POST `/MyFAP/GetAllActiveCampus` | `{}` | `{}` | Credential bootstrap | `HN` | Đọc bootstrap; không refresh/retry | `module_599.js:580,843-861` |
| `GetApiActive` | v2/public/diagnostic | POST `/MyFAP/GetApiActive` | `{}` | `{}` | Credential bootstrap | `HN` | Đọc chẩn đoán; không refresh/retry | `module_599.js:1315,843-861` |
| `AuthenticationByFeId` | v2/student/login | POST `/MyFAP/AuthenticationByFeId` | `{}` | `{"token": <FEID access token>}` *(APK 2.0.9 thêm optional `device`)* | FEID access token | Campus đang handshake | Handshake; lưu thêm `refreshToken`/`expiresIn` gateway nếu có | `module_599.js:52-58`; APK build 34 `fn#7535` |
| `RefreshToken` | v2/student/session | POST `/MyFAP/RefreshToken` | `{}` | `{"refreshToken": <FAP refresh token>}` *(APK 2.0.9 thêm optional `device`)* | FAP key hiện tại | Campus của binding | Fast-path làm mới phiên trước khi fallback sang FEID OIDC | APK build 34 `fn#7730` |
| `Logout` | v2/student/session | POST `/MyFAP/Logout` | `{}` | `{"refreshToken": <FAP refresh token>}` | FAP key hiện tại | Campus của binding | Thu hồi phiên phía server (`logout --revoke`, timeout ≤ 4s) | APK build 34 `fn#7742` |
| `GetSemester` | v2/student/semesters | GET `/MyFAP/GetSemester` | `{}` | Không có | FAP key của binding v2 | Campus của binding | Đọc; refresh/retry tối đa một lần khi expiry rõ | `module_599.js:153-158,898-919` |
| `GetActivityStudent` | v2/student/schedule | GET `/MyFAP/GetActivityStudent` | `CampusCode`, `rollNumber`, `Semester` | Không có | FAP key của binding v2 | Campus của binding, khớp query | Đọc; refresh/retry tối đa một lần khi expiry rõ | `module_599.js:294-300,898-919` |

Bảng trên nêu các contract nền tảng của bootstrap, handshake và lịch học. Ma trận bên dưới là nguồn trạng thái đầy đủ của operation trong adapter hiện tại; kết quả live theo từng nhóm command nằm trong [coverage Phase 4](../discovery/phase4-coverage.md).

Mọi request v2 dùng `ClientCode: MyFAP`, `CampusCode`, `Authorization` và `Checksum: <base64-signature>:<unix-second>`. Các header client theo bản ghi app gồm `User-Agent: okhttp/4.9.2`, `Accept: application/json, text/plain, */*` và `Accept-Encoding: gzip`, áp dụng cho cả GET lẫn POST. GET không có body và không thêm `Content-Type`; POST gửi JSON có `Content-Type: application/json`.

Chữ ký là HMAC-SHA256 trên chuỗi `<credential>MyFAP<timestamp>`, dùng bytes UTF-8 của khóa giao thức. Padding `=` trong Base64 được đổi thành `%3d` đúng một lần ở giá trị header. Query không chứa bearer token hay checksum.

Bootstrap dùng campus theo hợp đồng của app, độc lập với campus đang lưu trong session. `GetSemester` giữ query rỗng; lịch học dùng đúng casing `CampusCode`, `rollNumber` và `Semester` của proxy.

Các path trên dùng base `https://fap-proxy.fpt.edu.vn/MyFAP/` nối với tên operation. Credential Bearer cũng là identity đưa vào checksum của từng request; bootstrap dùng định danh giao thức, handshake dùng FEID access token, các operation đọc dùng FAP key đã handshake cho v2. Ngoài hai bootstrap có header campus HN, header campus lấy từ binding đã chọn. Bootstrap không retry qua FEID; handshake do auth điều phối, không tự replay; operation đọc refresh/retry tối đa một lần khi có tín hiệu expiry rõ. Các luồng FEID và dữ liệu hiện tại giới hạn account student.

Nguồn trực tiếp trong `analysis/modules/module_599.js` của workspace: handshake `52-75`, GetSemester `153-164`, schedule `294-302`, header builder `741-780`, bootstrap POST `843-885`, GET/POST transport `904-1080`. V2 giữ payload envelope để lớp API phân loại lỗi, không dùng nhánh trả `[]` của app để che thất bại.

Các route trên cùng dùng base URL `https://fap-proxy.fpt.edu.vn/MyFAP/`. Header và signer được đối chiếu với `module_599.js:719-777`; các literal khóa và credential không được chép vào tài liệu. Token FEID/FAP thật không xuất hiện trong fixture.

## Ma trận route v2

`supported` nghĩa là operation nằm trong `SUPPORTED_OPERATIONS` của adapter v2 hiện tại; `unsupported` nghĩa là chưa có capability trong adapter. `stub` là hàm trong APK không có implementation nghiệp vụ đủ để dựng thành capability. Adapter không giả lập route bằng cách trả danh sách rỗng. Trạng thái triển khai không thay thế bằng chứng live hoặc positive case; xem [coverage Phase 4](../discovery/phase4-coverage.md).

| Operation | Method | Trạng thái adapter | Ghi chú contract |
|---|---:|---|---|
| `AuthenticationByGoogleAccessToken` | `POST` | unsupported | Body token, chưa có luồng CLI tương ứng |
| `AuthenticationByFeId` | `POST` | supported | FEID token trong body và Bearer header; build 34 trả thêm `refreshToken`/`expiresIn` và tùy chọn gắn `device` |
| `AuthenticationByFeIdCode` | `POST` | unsupported | Nhánh code exchange của app đang tắt |
| `GetStudentById` | `GET` | supported | Query `CampusCode`, `rollNumber` |
| `RetriveImage` | `GET` | supported | Phase 6: photo JSON opaque; không fetch/decode ảnh |
| `CheckUpdateProfile` | `GET` | supported | Build 32: query `CampusCode`, `rollNumber`, không `Authen` |
| `GetSemester` | `GET` | supported | Query rỗng |
| `GetSubjets` | `GET` | supported | Query `CampusCode` |
| `GetSubjectBySemester` | `GET` | supported | Phase 6: query `CampusCode`, `Semester`; không rollNumber |
| `GetCourseOfSemester` | `GET` | supported | Phase 6: query `CampusCode`, `semester`, `rollNumber` |
| `GetStudentMark` | `GET` | supported | Query `CampusCode`, `rollNumber`, `Semester` |
| `GetSemesterMark` | `GET` | supported | Build 32: query `CampusCode`, `rollNumber`, không `Authen`/kỳ; reader riêng; CLI v2/HN đã live 200/200 |
| `GetMarkByCourse` | `GET` | supported | Query `CampusCode`, `CourseId`, `rollNumber` |
| `AcademicTranscript` | `GET` | supported | Phase 6: query `CampusCode`, `rollNumber`; policy bound key, live chưa xác minh |
| `GetDiemphongtrao` | `GET` | supported | Phase 6: query `CampusCode`, `rollNumber`, `semester`; policy bound key |
| `GetActivityStudent` | `GET` | supported | Query `CampusCode`, `rollNumber`, `Semester` |
| `GetActivityStudentByWeek` | `GET` | supported | Query thêm `week`, `year` |
| `GetScheduleExam` | `GET` | supported | Query `CampusCode`, `rollNumber`, `Semester` |
| `GetWeekByDate` | `GET` | supported | Query `date` |
| `GetStudentAttendances` | `GET` | supported | Query `CampusCode`, `Semester`, `rollNumber` |
| `GetCourseAttendance` | `GET` | supported | V2 đổi chữ hoa; query có `SubjectCode`, `ClassName` |
| `GeFeeByRoll` | `GET` | supported | Query `CampusCode`, `rollNumber` |
| `GetTuitionNotice` | `GET` | supported | Build 34: query `rollNumber` (không `CampusCode` ở query; giữ ở header); **chưa kiểm chứng live** |
| `GetBalance` | `GET` | supported | Phase 6: query `CampusCode`, `rollNumber`; giữ payload, không diễn giải nợ |
| `GetTop10News` | `GET` | supported | Query `CampusCode`, `type` |
| `SearchNews` | `GET` | supported | Phase 6: query `CampusCode`, `type`, `keysearch` |
| `GetApplication` | `GET` | supported | Build 32: query `CampusCode`, `rollNumber`, không `Authen` |
| `CheckOpenFeedBack` | `GET` | supported | Build 32: query `CampusCode`, `rollNumber`, không `Authen` |
| `AddRate` | `POST` | unsupported | Build 34 viết lại: query `rollNumber` (bỏ `Authen`/`rateid`); JSON body `{id, rateValue, rateComment}` (bắt buộc comment khi `<= 3` sao, tối đa `2500` ký tự) |
| `UpdateTokedevices` | `GET` | unsupported | Query `CampusCode`, `Email`, `tokendevice` |
| `GetNotificationByRoll` | `GET` | supported | Build 32: query `CampusCode`, `rollNumber`, không `Authen` |
| `UpdateTokenDonor` | `GET` | unsupported | Donor flow |
| `GetNotificationByDonor` | `GET` | unsupported | Build 32 bỏ query `Authen`; chưa mở donor capability |
| `GetTokenWithEmp` | `GET` | unsupported | Employee flow |
| `GetAllActiveCampus` | `POST` | supported | Body `{}` |
| `GetCampusInfo` | `GET` | supported | Query `CampusCode`, `rollNumber` |
| `GetStudentFeedbacks` | `GET` | supported | Phase 6 mở rộng: query `CampusCode`, `rollNumber` (không query `Authen` theo bytecode dòng 613); item schema chưa positive |
| `GetStudentFeedbackForm` | `GET` | unsupported | Query `CampusCode`, `rollNumber`, `feedbackId`; chờ feedbackId thật |
| `SubmitStudentFeedback` | `POST` | unsupported | Body nghiệp vụ |
| `GetVersion` | `POST` | supported | Phase 6 mở rộng: caller APK dùng GET nhưng proxy trả 405 với GET; POST body `{}` bootstrap đã probe 24/10/2026; v1 đã 404 |
| `GetApiActive` | `POST` | supported | Bootstrap chẩn đoán trạng thái proxy |
| `GetStudentRate` | `GET` | supported | Build 34 bỏ stub ở v2: query `rollNumber` (không `CampusCode` ở query; giữ ở header); **chưa kiểm chứng live** |
| `RefreshToken` | `POST` | supported | Build 34: JSON body `{"refreshToken"}` (APK gắn `X-Firebase-AppCheck` `limitedUse`); CLI dùng làm fast-path kèm fallback FEID OIDC; **chưa kiểm chứng live** |
| `Logout` | `POST` | supported | Build 34: JSON body `{"refreshToken"}`, `logout --revoke` gọi best-effort; **chưa kiểm chứng live** |
| `GetConnect` | Không có | stub | APK chỉ nối lại một đối tượng kết nối đã có |
| `GetLoginDonor` | Không có | stub | APK trả trạng thái tạm, chưa có contract login donor |

Sau nhóm cập nhật build 34, ma trận có **35 operation** được hỗ trợ trong code: 29 operation đọc, 3 bootstrap, 1 handshake và 2 quản lý phiên gateway (`RefreshToken`, `Logout`). `doctor --api-version v2 --online` gọi `GetApiActive` rồi `GetVersion` bằng bootstrap, không xác nhận session hoặc campus tài khoản. Capability mới chưa đồng nghĩa đã nghiệm thu live; xem [coverage Phase 6](../discovery/phase6-coverage.md). Xem thêm [bảng hợp nhất command/method/URL v1 và v2](command-endpoints.md) để phân biệt capability trong adapter, command thực sự tồn tại và kết quả live.

Ở build 31, bảy route có query `Authen` là `CheckUpdateProfile`, `GetSemesterMark`, `GetApplication`, `CheckOpenFeedBack`, `AddRate`, `GetNotificationByRoll` và `GetNotificationByDonor` (`module_599.js:136,223,429,443,467,491,532`). Build 32 (`module_604.js`, fn#7514/7538/7594/7598/7614/7622) bỏ trường này ở cả sáu GET. Sang build 34 (`554_AlertMaintain.js`, `module_604.js`, `fn#7623/7644/7649/7730/7742`), APK thêm `GetTuitionNotice`, mở triển khai thật cho `GetStudentRate`, viết lại `AddRate` sang JSON body, bổ sung `RefreshToken`/`Logout`, và mở rộng phát hiện `code == "201"` + `message == "Token invalid"` cho v2.

CLI áp dụng query mới cho `GetTuitionNotice` và `GetStudentRate` (không đưa `CampusCode` vào query; giữ trong header), đồng thời chưa hỗ trợ ghi `AddRate` hoặc donor. Route điểm danh chi tiết tiếp tục dùng alias v2 `GetCourseAttendance`; contract v1 giữ nguyên.

## Giới hạn hiện tại

- Chưa tích hợp auto-detect/fallback; `GetApiActive` chỉ là request chẩn đoán.
- Chưa xác nhận live schema của proxy cho các route unsupported.
- Không tự động đổi phiên bản session đã lưu khi handshake thất bại.
- Không dùng response rỗng để che route stub, HTTP 404 hoặc capability chưa biết.

Inventory được đối chiếu với các caller `MyFAP/*` trong `module_599.js`; các hàm stub nằm tại `21-31` và `458-460`. Service survey tiếp tục dùng host, checksum và contract riêng, không đi qua transport proxy này.
