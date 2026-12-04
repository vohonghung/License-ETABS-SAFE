# Trao đổi & Học Tập — License ETABS/SAFE + Optimization + Đào tạo

Một file HTML duy nhất (`index.html`), không cần build. Gồm 3 nhóm chức năng,
dùng chung 1 lượt đăng nhập và 1 backend:

- **Dashboard / Đăng ký & Lịch tuần / Báo cáo** — quản lý license ETABS &amp;
  SAFE.
- **Optimization** — backlog việc thủ công/lặp lại cần cải tiến.
- **Đào tạo** — chủ đề cần đào tạo cho team.

## Đăng nhập

Đăng nhập bằng **tên đăng nhập (username) + mật khẩu** (mật khẩu mặc định
`123456`, đổi được ở nút "Đổi mật khẩu"). Username **tự sinh từ họ tên**, không
cần khai báo riêng: lấy chữ cái đầu của (tên đệm + tên) ghép với họ, viết
thường không dấu — vd "Võ Hồng Hưng" → `hhvo`, "Nguyễn Tấn Lợi" → `tlnguyen`
(xem hàm `usernameOf()` trong `<script>`). Ai quên username cứ áp công thức
này với tên đầy đủ của mình là ra.

Không còn khái niệm mã máy/tab "Thiết bị" nữa — toàn bộ tính năng đối chiếu
mã máy, tra cứu, báo cáo vi phạm đã bỏ. **Chỉ admin** (`hhvo` — Võ Hồng Hưng,
`pgnguyen` — Nguyễn Phi Gia) mới thấy và dùng được card **"Thêm người dùng"**
trên Dashboard — chỉ cần nhập họ tên, app tự sinh username + đặt mật khẩu mặc
định 123456. Admin xác định theo tên nằm trong `ADMIN_NAMES`, khai báo gần
cuối phần `<script>` của `index.html`.

## Dữ liệu lưu ở đâu — Firebase Firestore (realtime)

Toàn bộ dữ liệu (license, hàng chờ, lịch tuần, báo cáo, Optimization, Đào
tạo, danh sách người...) nằm chung trong **một document Firestore**
(`licmgr/state`), và mọi thay đổi được **đẩy realtime** tới mọi người đang mở
trang (`onSnapshot`) — không còn polling định kỳ như bản Google Apps Script
trước đó, độ trễ giữa các máy chỉ còn dưới 1 giây.

### Cách cấu hình (làm 1 lần)

1. Vào https://console.firebase.google.com → **Add project** (dùng tài khoản
   Google bất kỳ) → đặt tên tuỳ ý.
2. **Build → Firestore Database → Create database** → chọn **production
   mode** → chọn region gần Việt Nam (vd `asia-southeast1`).
3. Tab **Rules** → dán nội dung file [`firestore.rules`](firestore.rules)
   trong repo này → **Publish**.
4. **Project settings** (icon bánh răng) → **Your apps** → bấm biểu tượng
   `</>` (Web) → đặt tên app tuỳ ý (không cần Hosting) → Firebase hiện ra
   object `firebaseConfig`.
5. Mở `index.html`, tìm khối:
   ```js
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     projectId: "YOUR_PROJECT",
     storageBucket: "YOUR_PROJECT.appspot.com",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```
   thay bằng giá trị Firebase vừa cho, rồi commit/push.

Nếu `firebaseConfig.apiKey` vẫn còn để `"YOUR_API_KEY"` (chưa cấu hình), app
tự chuyển sang lưu tạm bằng `localStorage` trên máy đó (chế độ thử, không
chia sẻ được) — không lỗi, không trắng trang.

## Deploy — Vercel (tự động từ GitHub)

Trang chạy tại https://license-etabs-safe.vercel.app (Vercel project
`license-etabs-safe`, preset "Other", không build — Vercel phục vụ thẳng
`index.html`).

Vercel project được nối với repo GitHub, nên:

- `git push` lên nhánh **`main`** → tự deploy **Production** sau ~10 giây.
- Push lên nhánh khác / mở Pull Request → Vercel tạo **Preview URL** riêng để
  thử trước, không ảnh hưởng production.

Quy trình làm việc hằng ngày:

```bash
git pull                 # lấy bản mới nhất trước khi sửa
# ... sửa index.html ...
git add -A
git commit -m "Mô tả thay đổi"
git push                 # Vercel tự deploy
```

Deploy tay (khi cần, không qua GitHub): `vercel --prod`.

**Lưu ý:** `firestore.rules` KHÔNG được deploy cùng — mỗi khi sửa file này phải
dán lại vào Firebase Console → Firestore → Rules → Publish.

## Lưu ý / giới hạn

- Đăng nhập theo username tự sinh + mật khẩu là cơ chế đơn giản (không mã hoá
  nâng cao, mật khẩu lưu thẳng trong `db.pw`), phù hợp công cụ nội bộ không có
  dữ liệu nhạy cảm — không dùng cho hệ thống cần bảo mật cao. Username sinh
  theo họ tên nên có thể đoán được nếu biết tên đầy đủ của đồng nghiệp — đổi
  mật khẩu mặc định ngay sau lần đăng nhập đầu tiên.
- Firestore rule đang mở (`allow read, write: if true` cho đúng 1 document)
  vì app không dùng Firebase Auth — ai có `apiKey` của project vẫn gọi được
  Firestore trực tiếp, bỏ qua mọi kiểm tra ở giao diện. Đây là đánh đổi có
  chủ đích để giữ app đơn giản, cùng mức tin cậy như bản Google Apps Script
  trước đó (không có kiểm soát truy cập ở tầng server).
- **Giới hạn dung lượng:** Firestore giới hạn 1 document ≤ 1MB. Toàn bộ dữ
  liệu app nằm trong 1 document (`licmgr/state`), nên nếu lịch sử sử dụng /
  báo cáo tích lũy quá nhiều theo thời gian, có thể cần dọn bớt (nút "Xóa
  toàn bộ dữ liệu thử" ở tab Báo cáo, hoặc xóa tay các mảng `history`/
  `queueLog`/`handovers` cũ trong Firestore console).
- Việc ghi luôn ghi đè **toàn bộ** document (giống bản Apps Script cũ) — nếu
  2 người thao tác đúng cùng một khắc, người ghi sau có thể ghi đè thay đổi
  của người trước. Nhờ đồng bộ realtime (không phải chờ 5 giây như trước),
  rủi ro này đã giảm rất nhiều so với bản cũ, nhưng chưa phải bằng 0.
