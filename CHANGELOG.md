# Lịch sử thay đổi

## [0.2.2] - Chưa phát hành

### API v2 theo myFAP Android 2.0.9 (build 34)

- Thêm lệnh `myfap other tuition-notice` gọi `GET /MyFAP/GetTuitionNotice` trên proxy API v2 (query `rollNumber`, giữ `CampusCode` ở header). Đã kiểm chứng live trên v2/HN: HTTP/body `200`, schema `data` dương tính gồm `tuitionDue`, `paymentDeadline`, `overpaidAmount`, `insufficientBalance`.
- Mở khóa `myfap other rating list` (`GetStudentRate`) trên API v2 sau khi build 34 gỡ trạng thái stub (query `rollNumber`, giữ `CampusCode` ở header). Đã kiểm chứng live trên v2/HN: HTTP/body `200`, `data` là danh sách dương tính gồm `id`, `content`, `type`, `serviceCode`, `serviceName`, `counterNo`, `studentNo`, `rateValue`, `rateComment`, `dateRate`, `createdAt`, `isRate`, `idRate`.
- Mở rộng nhận diện hết phiên ứng dụng `code == "201"` kèm `message == "Token invalid"` cho các request đọc có xác thực trên API v2 (bên cạnh v1).
- Hỗ trợ tùy chọn vòng đời phiên gateway v2: lưu `fap_refresh_token`/`fap_expires_at` từ `AuthenticationByFeId`, ưu tiên fast-path `POST /MyFAP/RefreshToken` kèm fallback tự động về FEID OIDC nếu lỗi hoặc bị App Check từ chối, và thêm cờ `myfap logout --revoke` gọi best-effort `POST /MyFAP/Logout` (mặc định `logout` vẫn chỉ xóa local offline). Hai endpoint phiên này **chưa kiểm chứng live**.
- Đồng bộ tài liệu gate cho contract `AddRate` mới ở build 34 (`POST` JSON body `{id, rateValue, rateComment}`); chưa mở lệnh ghi.

### Quy trình phát hành PyPI

- Rút gọn `publish.yml` và `testpypi.yml`: bỏ job `preflight` trùng lặp để gộp xác minh manifest + đối chiếu PyPI trực tiếp trong job `publish`, và thu gọn job hậu kiểm `verify` xuống 1 runner `ubuntu-latest` / Python `3.11` (do `ci.yml` đã smoke đủ matrix OS/Python trước đó).
- Sửa `scripts/smoke_index.py` để xác minh đồng thời cả PyPI JSON API lẫn Simple API (PEP 691) trước khi chạy `pip install` (khắc phục lỗi race cache CDN giữa hai endpoint), nâng giới hạn retry mặc định trên workflow lên `--attempts 10 --delay 15` và hiển thị tên bước lỗi an toàn.

## [0.2.1] - 19/11/2026

### API và dữ liệu

- Đã cập nhật năm GET proxy v2 theo myFAP Android 2.0.7/build 32: profile, marks summary, applications, kiểm tra feedback và notification bỏ query `Authen`. Credential vẫn nằm trong Bearer/Checksum; header dùng key mới sau refresh. V1 và output giữ nguyên. Cả năm command đã được nghiệm thu trên CLI v2/HN với HTTP/body 200; xem bằng chứng từ app, CLI và các giới hạn tại [báo cáo build 32](docs/discovery/build32-verification.md).

## [0.2.0] - 18/11/2026

### API và dữ liệu

- Thêm tùy chọn `--ics` và `--full` cho `myfap exams`: xuất lịch thi ra định dạng iCalendar chuẩn RFC 5545 (giờ Việt Nam, UID/DTSTAMP UTC, CRLF); mặc định xuất ICS đưa đầy đủ các thông tin quan trọng (Môn, Phòng thi `roomNo`, Ngày công bố `dateofPublication`), chỉ ẩn mã slot UUID, ghi chú phụ và điểm danh; cờ `--full` kèm toàn bộ thông tin phụ vào sự kiện lịch; xuất JSON mặc định tiếp tục bảo toàn đầy đủ 100% dữ liệu gốc.
- Thêm `myfap other feedbacks` đọc danh sách feedback student qua `GetStudentFeedbacks`, chỉ có trên proxy API v2; envelope đã kiểm chứng live nhưng item schema chưa có positive (danh sách rỗng trên tài khoản kiểm chứng).
- `transcript --pretty` phân tích HTML bảng điểm toàn khóa thành JSON cấu trúc: mỗi bảng giữ header riêng (bảng chính 10 cột `No`…`Status`, bảng phụ 7 cột) và hàng dữ liệu keyed theo header, chuẩn hóa `&nbsp;`; không dùng `--pretty` vẫn giữ chuỗi HTML nguyên bản theo contract.
- `doctor --api-version v2 --online` báo thêm `backend_version` qua `GetVersion` POST bootstrap; GET bị proxy từ chối 405 và route v1 đã 404. `myfap version` vẫn chỉ đọc package version offline.
- Thêm [phân tích khoảng trống endpoint](docs/discovery/endpoint-gap-analysis.md) đối chiếu 82 route của APK với adapter: CLI phủ toàn bộ operation đọc student (ngoại trừ `GetStudentFeedbackForm` đang gate có chủ đích chờ `feedbackId` thực tế); donor/employee, login thay thế và OTA được ghi rõ out of scope.
- Chuyển training và nhóm rating vào `other`: dùng `myfap other training` và `myfap other rating list`, không giữ command root cũ. Endpoint, policy retry và capability từng version không đổi.

- Đặt API v2 làm mặc định khi chưa có session. Thứ tự chọn version: option `--api-version`, biến môi trường `MYFAP_API_VER`, binding session, rồi v2; session cũ thiếu trường version vẫn được hiểu là v1. Không tự chuyển version khi gặp lỗi.
- Bổ sung adapter v2 cho các lệnh đọc hiện có: kỳ học, lịch học/lịch tuần, điểm, lịch thi, điểm danh, đơn từ, news, thông tin sinh viên/campus, học phí, môn học, thông báo và kiểm tra feedback/profile. Survey tiếp tục dùng dịch vụ và chữ ký riêng.
- Coi ID kỳ học là opaque, chọn kỳ mới nhất theo `startDate` và giữ thứ tự server khi ngày trùng nhau. Query dùng đúng tên trường theo từng operation.
- Giữ stdout JSON/ICS tách khỏi log và lỗi trên stderr; xuất tiếng Việt an toàn hơn trên Windows, kể cả bảng Rich và help.
- Bổ sung xử lý bảng điểm HTML ba cột `Item/Weight/Value`, giữ thông tin khi có `rowspan`. ICS giữ UTF-8, CRLF và thêm `UID`/`DTSTAMP` UTC cho từng sự kiện.

### OAuth và session

- Gia cố đăng nhập FEID bằng discovery, PKCE, state/nonce và xác minh ID token. Identity sinh viên lấy từ handshake FAP, không suy ra từ access token chưa xác minh.
- Ràng buộc session với campus, API version và loại tài khoản; đổi binding phải handshake lại. Giữ session cũ thiếu version theo v1.
- Lưu session nguyên tử và khóa liên tiến trình. Bảo toàn refresh token đã rotate khi handshake tiếp theo thất bại.
- Chỉ refresh/retry thao tác đọc tối đa một lần khi có tín hiệu hết phiên rõ ràng. Lỗi operation, timeout, 5xx hoặc App Check không tự gây refresh, logout hay fallback version.
- `login` có thể phục hồi session sai cấu trúc, thiếu identity hoặc đã nhận `invalid_grant`; lỗi mạng/storage không bị coi là hết phiên.

### Chuẩn bị phát hành

- Chuẩn bị pipeline từ tag stable: kiểm tag/version và quan hệ với `main`, gọi CI tái sử dụng trên đúng SHA, dùng một bộ wheel/sdist cùng manifest SHA-256, rồi tách publish, kiểm tra index và GitHub Release theo quyền tối thiểu.
- Bổ sung runbook xử lý upload một phần, retry và version lỗi; TestPyPI là rehearsal thủ công riêng, không phải nghiệm thu backend và không tự promote sang PyPI.
- Workflow được chuẩn bị không có nghĩa đã publish thành công. Việc tạo/push tag, duyệt environment, upload và tạo GitHub Release cần nghiệm thu riêng.

### Kiểm chứng và giới hạn còn mở

- Báo cáo Phase 4 ghi nhận các luồng đọc v2 trên HN, gồm login/refresh và JSON/ICS; đây không phải bằng chứng cho mọi campus, tài khoản hoặc route.
- **V1/APHL:** `news` và `other notification` vẫn trả HTTP 200/body 201 với `data: null`; `other fee` vẫn trả HTTP 404 trong lượt chạy lại ngày 19/10/2026. Request đã được đối chiếu với app, nhưng nguyên nhân chưa được xác định. CLI giữ lỗi, không coi là dữ liệu rỗng, hết phiên hoặc route ngừng hỗ trợ trên mọi campus.
- **Phase 6 v1/APHL, ngày 24/10/2026:** courses và marks summary trả HTTP 404; news search/training trả HTTP 200/body 201, data null. CLI giữ lỗi và không fallback; nguyên nhân chưa rõ. V2/HN đã đọc được các command tương ứng, không thay thế kiểm chứng v1.
- **Fee/survey positive:** theo quyết định ngày 19/10/2026, chờ dữ liệu nghiệp vụ phù hợp và không chặn chuyển sang Phase 5. Schema live có dữ liệu vẫn **chưa kiểm chứng**; fee HTTP/body 200 hoặc survey not-found không đủ để đóng các mục này.
- ICS đã được đọc bằng reader độc lập `icalendar`; chưa xác nhận import vào Google Calendar/Outlook. Reader `ics` hiện có giới hạn recursion với lịch lớn.
- Phase 6 đã bổ sung transcript, balance, courses/training, subjects theo kỳ, tìm news, ảnh JSON, marks summary, doctor và (24/10/2026) `other feedbacks` cùng `backend_version` cho doctor online; xem coverage Phase 6 và phân tích khoảng trống endpoint. Rating list student/v1 đã có code/fixture; v2 stub bị chặn. Feedback form/submit và thao tác ghi vẫn còn gate contract/schema, không được coi là đã hỗ trợ.
- **Finding robustness từ review Phase 6 (24/10/2026) — đã sửa theo quyết định maintainer trước khi phát hành:** `rowspan` không phải số nguyên không còn làm parser bảng điểm chi tiết crash (coi như 1); ICS nhận `isOnline` boolean, slot vượt nửa đêm kết thúc sang ngày hôm sau và `slotTime` thiếu dấu gạch báo lỗi rõ ràng; tên file xuất thay ký tự đường dẫn để không thoát thư mục `--output`. Chi tiết tại [TODO](docs/discovery/todo.md).
- Maintainer phải chấp nhận rõ phạm vi hỗ trợ và các lỗi v1 còn mở trước khi tạo tag. CI xanh không thay thế nghiệm thu API thật hoặc quyết định này.

## [0.1.8] - Mốc trước 0.2.0

- Chuyển quy trình phát triển sang uv, bổ sung lockfile và hướng dẫn môi trường dev.
- Sửa lệnh `myfap version` để đọc metadata của distribution `myfap`.
- Giữ setuptools, entry point CLI và phạm vi Python >=3.9.

Phần lịch sử này chỉ tóm tắt nội dung migration đã được ghi nhận; không bổ sung kết luận live hoặc thay đổi ngày phát hành cũ.
