# Bài 03 — Đọc dòng lỗi: Phân biệt test đỏ vì môi trường với đỏ vì hành vi còn thiếu

## 1. Chạy `npm test` lần đầu (trước khi sửa)

- **Lệnh chạy:** `npm test` (bản gốc tại commit `6675990`, log đầy đủ lưu tại `evidence/01-before-fix-env-error.txt`).
- **Dòng lỗi đầu tiên:**

```text
Error [ERR_MODULE_NOT_FOUND]: Cannot find module 'C:\Users\D365\Downloads\homework-session-11-bank\ex03\app\tests\support\server.js' imported from C:\Users\D365\Downloads\homework-session-11-bank\ex03\app\tests\blank-title.test.js
```

- **Trả lời câu hỏi: Máy chủ đã được gọi chưa?**
  - **Chưa.** Tiến trình chạy `tests/blank-title.test.js` bị dừng ngay từ pha nạp module ESM (`import {startTestServer} from './support/server.js'`) do tệp `tests/support/server.js` không tồn tại (tệp thật trong dự án là `tests/support/app-server.js`).
  - Hàm `startTestServer()` trong `before()` chưa được gọi, máy chủ thử nghiệm của tệp test này chưa hề khởi động, và chưa có bất kỳ HTTP request `POST /api/bookings` nào được gửi tới máy chủ.
  - Vì vậy, Nam chưa tin câu nói *"đỏ rồi, cho viết code thôi"* của Hà là hoàn toàn đúng: đây là **test đỏ vì lỗi môi trường / lỗi import trong mã test**, không phải đỏ vì thiếu hành vi sản phẩm.

---

## 2. Sửa riêng lỗi làm test không chạy được và chạy lại (bước Đỏ đúng lý do)

- **Thay đổi duy nhất ở tệp test (`tests/blank-title.test.js`):**
  - Đổi `import {startTestServer} from './support/server.js';` thành `import {startTestServer} from './support/app-server.js';`.
  - Không chỉnh sửa bất kỳ tệp mã sản phẩm nào (`server/`, `src/`).
- **Chạy lại `npm test`** (log đầy đủ tại `evidence/02-red-missing-behavior.txt`):
  - Cả 2 bài test `T1`, `T2` trong `tests/blank-title.test.js` đã khởi động được máy chủ và gửi request thật (tổng số test tăng từ `9` lên `10`: `pass 9, fail 1`).
  - Bài test `T1: nội dung chỉ có dấu cách thì bị từ chối` đỏ đúng vì hành vi nghiệp vụ còn thiếu (`!'   '` trong JavaScript bằng `false` nên máy chủ vẫn cho phép lưu và trả mã `201`).
- **Dòng "nhận ... mong ...":**
  - **Tóm tắt:** **nhận `201`, mong `400`**.
  - **Trích nguyên văn đầu ra assertion từ `node --test`:**

```text
not ok 1 - T1: nội dung chỉ có dấu cách thì bị từ chối
  ---
  error: |-
    Expected values to be strictly equal:

    201 !== 400
  code: 'ERR_ASSERTION'
  name: 'AssertionError'
  expected: 400
  actual: 201
  operator: 'strictEqual'
```

- **Commit riêng tệp test:** `289826c` (`test: fix support server import path in blank-title.test.js`).

---

## 3. Viết code sản phẩm để cả bộ qua và kiểm bằng `git diff --stat`

- **Thay đổi trong `server/index.js`:**
  - Bổ sung kiểm tra nội dung sau khi cắt khoảng trắng hai đầu:
    `const isValidTitle = typeof title === 'string' && title.trim().length > 0;`
  - Từ chối ngay với HTTP `400` (`{error: 'Thông tin chưa hợp lệ'}`) nếu `!isValidTitle`, trước khi thực thi bất kỳ lệnh `INSERT INTO bookings` nào (đảm bảo **không lưu**).
- **Kiểm tra không sửa tệp test bằng `git diff --stat`** (lưu tại `evidence/04-git-diff-stat.txt`):

```text
 server/index.js | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

- **Kiểm tra `git diff -- tests`:** Rỗng (tệp test giữ nguyên 100% so với commit đỏ `289826c`).
- **Kết quả chạy `npm test` sau khi sửa** (lưu tại `evidence/03-green-all-pass.txt`):
  - `tests 10, pass 10, fail 0` (toàn bộ bộ test đều xanh).
  - Commit mốc xanh: `7024068` (`fix: reject whitespace-only meeting title with 400`).

---

## 4. Bảng đối chiếu các mốc chạy test (Phân biệt đỏ môi trường vs. đỏ hành vi)

| Mốc | Trạng thái | Máy chủ đã được gọi chưa? | Dòng lỗi / Kết quả chính | Phân loại nguyên nhân | Bằng chứng & Commit |
|---|---|---|---|---|---|
| 1. Bản gốc ban đầu | Đỏ (`pass 8, fail 1` / 9 mục) | **Chưa** | `Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../tests/support/server.js'` | Đỏ vì môi trường / lỗi import tệp test (chưa được viết code sản phẩm) | `evidence/01-before-fix-env-error.txt` (`6675990`) |
| 2. Sau khi sửa import test | Đỏ (`pass 9, fail 1` / 10 test) | **Đã gọi** (`POST /api/bookings`) | `AssertionError: Expected values to be strictly equal: 201 !== 400` (**nhận `201`, mong `400`**) | Đỏ vì hành vi nghiệp vụ còn thiếu (đủ điều kiện viết code sản phẩm) | `evidence/02-red-missing-behavior.txt` (`289826c`) |
| 3. Sau khi sửa `server/index.js` | Xanh (`pass 10, fail 0` / 10 test) | **Đã gọi** (`POST /api/bookings`) | Tất cả 10/10 bài test đều qua; `git diff --stat` chỉ đổi `server/index.js` | Hành vi đã đáp ứng đủ tiêu chí trong `docs/criteria.md` | `evidence/03-green-all-pass.txt`, `evidence/04-git-diff-stat.txt` (`7024068`) |

---

## 5. Bảng kiểm thử trực tiếp trên trình duyệt (`http://localhost:5190`)

| Trường hợp thử | Dữ liệu nhập ở ô `Nội dung` | Hành vi quan sát trên giao diện | Kết quả lưu dữ liệu | Ảnh chụp màn hình |
|---|---|---|---|---|
| 1. Nội dung toàn dấu cách | `"     "` (chỉ gồm dấu cách) | Bị từ chối đặt phòng, hiển thị thông báo lỗi màu đỏ `Vui lòng nhập nội dung cuộc họp` | Không tạo bản ghi mới trong `Lịch của tôi` | `evidence/05-browser-blank-title.png` |
| 2. Nội dung bình thường | `"Họp nhóm tổng kết tuần"` | Đặt thành công, hiển thị thông báo `Đã đặt phòng` | Xuất hiện thẻ lịch `Họp nhóm tổng kết tuần` với trạng thái `Đã đặt` ở màn `Lịch của tôi` | `evidence/06-browser-valid-title.png`, `evidence/07-browser-my-bookings.png` |
