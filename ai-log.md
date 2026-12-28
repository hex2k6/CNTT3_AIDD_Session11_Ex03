# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | `Chạy npm test trong ex03/app, giữ nguyên mã nguồn hiện tại, ghi toàn bộ đầu ra vào evidence/01-before-fix-env-error.txt và cho biết dòng lỗi đầu tiên là gì, máy chủ đã được gọi chưa.` | Báo lỗi `Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../tests/support/server.js' imported from .../tests/blank-title.test.js` (`tests 9, pass 8, fail 1`). Xác nhận máy chủ chưa được gọi vì tệp test dừng ngay lúc nạp module. | Đọc `evidence/01-before-fix-env-error.txt` và mở `tests/support/` thấy tệp thật là `app-server.js`. Quyết định chưa viết code sản phẩm mà giao sửa riêng đường dẫn import trong tệp test trước. |
| 2 | `Chỉ sửa lỗi đường dẫn import trong tests/blank-title.test.js để test chạy được, tuyệt đối không sửa code sản phẩm trong server/ hay src/. Chạy lại npm test và lưu kết quả vào evidence/02-red-missing-behavior.txt.` | Sửa `'./support/server.js'` thành `'./support/app-server.js'` trong `tests/blank-title.test.js`. Chạy lại `npm test` ra `tests 10, pass 9, fail 1`; `T1` thất bại với `Expected values to be strictly equal: 201 !== 400` (`actual: 201`, `expected: 400`). | Chạy `git diff --stat` thấy chỉ có `tests/blank-title.test.js` thay đổi (`1 insertion, 1 deletion`). Đọc lỗi thấy test đã gọi máy chủ và đỏ đúng vì thiếu kiểm tra chuỗi toàn dấu cách. Quyết định commit riêng tệp test (`289826c`) rồi mới giao viết code. |
| 3 | `Viết code tối thiểu trong server/index.js để thỏa mãn docs/criteria.md và toàn bộ bộ test xanh, tuyệt đối không sửa bất kỳ tệp nào trong tests/. Chạy npm test và kiểm tra lại bằng git diff --stat.` | Thêm kiểm tra `const isValidTitle = typeof title === 'string' && title.trim().length > 0;` ở route `POST /api/bookings` trong `server/index.js` để trả `400` trước khi lưu DB. `npm test` đạt `10/10 pass`. | Kiểm tra `git diff --stat` thấy chỉ sửa `server/index.js` (`2 insertions, 1 deletion`) và `git diff -- tests` rỗng. Thực hiện thêm bước "Thử làm hỏng" và mở trình duyệt kiểm tra thực tế trước khi chốt commit xanh (`7024068`). |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | `tests 9, pass 8, fail 1` | `Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../tests/support/server.js' imported from .../tests/blank-title.test.js` | `6675990` |
| Đỏ (nếu bài có) | `npm test` | `tests 10, pass 9, fail 1` | `AssertionError [ERR_ASSERTION]: Expected values to be strictly equal: 201 !== 400` (nhận `201`, mong `400`) | `289826c` |
| Xanh | `npm test` | `tests 10, pass 10, fail 0` | Không còn lỗi (`fail 0`) | `7024068` |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Trong `server/index.js`, bỏ `.trim()` (đổi `title.trim().length > 0` thành `title.length > 0`) rồi chạy `npm test`. | **Test đỏ** (`not ok 1 - T1: nội dung chỉ có dấu cách thì bị từ chối`, `201 !== 400`, `pass 9, fail 1`). | Xác nhận `T1` thực sự canh đúng hành vi từ chối tiêu đề chỉ gồm dấu cách; khôi phục `.trim()` và chạy lại `npm test` xanh `10/10`. |
| Trong `server/index.js`, thử cho lệnh `INSERT INTO bookings` chạy trước rồi mới trả mã `400` khi `!isValidTitle`. | **Test xanh** (`pass 10, fail 0`). | Phát hiện `T1` mới chỉ kiểm mã `400` chứ chưa kiểm tra vế **"không lưu"** trong `docs/criteria.md`. Khôi phục ngay bản sạch bằng `git checkout -- server/index.js`, kiểm lại `npm test` (`10/10`) và ghi rõ khoảng trống này vào mục 5 (giữ nguyên tệp test theo đúng yêu cầu đề bài). |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở bản dự án nhận ban đầu, agent của Hà khi tạo `tests/blank-title.test.js` đã tự đoán tên module hỗ trợ là `./support/server.js` trong khi dự án thực tế đặt tên là `./support/app-server.js`. Ngoài ra, `T1` trong tệp test đó mới kiểm tra mã HTTP `400` mà chưa kiểm tra điều kiện "không lưu" trong `docs/criteria.md`.
- Phát hiện bằng cách nào: Chạy `npm test` đọc dòng lỗi đầu tiên thấy `ERR_MODULE_NOT_FOUND` ngay ở bước nạp tệp (máy chủ chưa hề được gọi), đối chiếu với `tests/booking-basics.test.js` và thư mục `tests/support/`; đồng thời phát hiện thiếu kiểm tra "không lưu" khi đọc kỹ `docs/criteria.md` và thực hiện phép thử làm hỏng thứ hai ở mục 3.
- Đã xử lý và kiểm lại ra sao: Yêu cầu sửa riêng dòng import trong `tests/blank-title.test.js` sang `./support/app-server.js`, kiểm tra `git diff --stat` chắc chắn chưa đụng vào code sản phẩm, chạy lại `npm test` để thấy lỗi chuyển sang `AssertionError: 201 !== 400` (đỏ đúng lý do nghiệp vụ), commit riêng tệp test (`289826c`), sau đó mới sửa `server/index.js` và kiểm tra lại bằng `git diff --stat` cùng `npm test` (`10/10 pass`).

## 5. Giải thích bằng lời của mình

- Test nào canh quy tắc, nó gửi gì và mong gì?
  - Hai bài test trong `tests/blank-title.test.js` trực tiếp canh quy tắc mới:
    1. `T1: nội dung chỉ có dấu cách thì bị từ chối`: gửi `POST /api/bookings` với `{date: '2099-08-03', title: '   '}` (cùng thông tin phòng/giờ hợp lệ mặc định từ `app.book`) và mong máy chủ trả về mã trạng thái `400`.
    2. `T2: nội dung bình thường vẫn được nhận`: gửi `POST /api/bookings` với `{date: '2099-08-04', title: 'Họp nhóm'}` và mong máy chủ chấp nhận với mã trạng thái `201`.
- Bộ test còn chưa canh điều gì?
  - Chưa kiểm tra vế **"không lưu"** của tiêu chí 1 trong `docs/criteria.md` (chưa gọi `app.listBookings()` sau `T1` để khẳng định không có bản ghi ngày `2099-08-03` trong cơ sở dữ liệu).
  - Chưa kiểm tra các loại ký tự khoảng trắng khác ngoài dấu cách như tab (`\t`), xuống dòng (`\n`, `\r\n`), hoặc trường hợp gửi `POST /api/bookings` ở chế độ đặt lặp hằng tuần (`repeatWeekly: true`) với tiêu đề toàn dấu cách.
  - Chưa kiểm tra trường hợp tiêu đề có chữ kèm khoảng trắng ở đầu/cuối (ví dụ `'  Họp nhóm  '`) xem dữ liệu lưu và hiển thị có hợp lệ như mong đợi không.
