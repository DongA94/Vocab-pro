# VocabPro

Web app học từ vựng và ngữ pháp tiếng Anh B2 → C1 cho người làm tài chính, kinh doanh. Site tĩnh, không cần build.

## 1. Chạy thử

- Nhanh nhất: mở `index.html` bằng trình duyệt.
- Để có đủ tính năng (cài app, chạy offline): chạy `python -m http.server 8000` trong thư mục này rồi mở `http://localhost:8000`.

## 2. Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub. Tài khoản miễn phí cần để repo **Public**.
2. Bấm **Add file → Upload files**, kéo toàn bộ nội dung thư mục này (cả thư mục `icons`) vào, rồi **Commit**. `index.html` phải nằm ở thư mục gốc của repo.
3. Vào **Settings → Pages**, mục Source chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi **Save**.
4. Đợi 1–2 phút, app có ở `https://<tên-github>.github.io/<tên-repo>/`.
5. Trên điện thoại, mở link đó. Android: menu ⋮ → Cài đặt ứng dụng. iPhone (Safari): Chia sẻ → Thêm vào MH chính.

**Mỗi lần cập nhật file, sửa `VERSION` trong `sw.js`** (vd. `vp-2026-12-23a` → `vp-2026-12-24a`).

Đang dùng bản cũ thì giữ nguyên địa chỉ web: tiến độ gắn với địa chỉ, đổi địa chỉ là bắt đầu lại từ đầu. Nên xuất file sao lưu trước khi thay file.

## 3. Bật tài khoản và bảng xếp hạng (Firebase, gói Spark miễn phí)

Bỏ qua phần này thì app vẫn chạy, chỉ không có đăng nhập và xếp hạng. Tên mục trong Firebase Console có thể thay đổi đôi chút.

1. Vào https://console.firebase.google.com → **Create a project**. Không cần Google Analytics.
2. **Authentication → Get started → Sign-in method → Email/Password → Enable**.
3. **Authentication → Users → Add user**: email `nhat@vocabpro.app`, đặt mật khẩu mạnh. Đây là tài khoản admin. **Làm bước này trước khi công khai link**, vì ai đăng ký được email admin trước sẽ thành admin.
4. **Firestore Database → Create database → Production mode**, chọn vùng gần Việt Nam (vd. `asia-southeast1`).
5. **Firestore Database → Rules**: xóa hết, dán toàn bộ `firestore.rules`, bấm **Publish**.
6. **Project settings (bánh răng) → Your apps → Web (`</>`)**: đăng ký app, copy `apiKey`, `authDomain`, `projectId`, `appId` vào `firebase-config.js`. Đây là định danh công khai, không phải mật khẩu.
7. **Authentication → Settings → Authorized domains → Add domain**: thêm `<tên-github>.github.io`.
8. Tăng `VERSION` trong `sw.js`, đưa file lên lại. Mở app, đăng nhập `nhat`, rồi vào **Cài đặt → Quản trị** để tạo tài khoản thành viên.

Muốn dùng tên admin khác: sửa **cả hai nơi**, `FIREBASE_ADMINS` trong `firebase-config.js` và email trong `firestore.rules`. Muốn đổi đuôi `vocabpro.app`: sửa thêm `ACC_DOMAIN` trong `account.js`.

Email là email ảo nên không có "quên mật khẩu". Thành viên quên thì admin xóa user trong Authentication, xóa hồ sơ trong Firestore, rồi tạo lại (điểm của người đó về 0).

## 4. Đồng bộ không cần tài khoản (GitHub Gist)

**Cài đặt → Đồng bộ**: tạo token chỉ có quyền `gist` rồi dán vào từng máy. Token chỉ lưu trong trình duyệt máy đó, không nằm trong mã nguồn hay file sao lưu.

## 5. Cập nhật dữ liệu

| Nội dung | File | Định dạng |
|---|---|---|
| Từ vựng | `words.js`, `words2.js` | `["từ","loại từ","nghĩa Việt","định nghĩa Anh","câu ví dụ","collocations"]` |
| Chủ đề của từ | `topics.js` (`TOPIC_OF`) | `"deck\|từ":"mã chủ đề"`. Thiếu thì từ vào nhóm danh từ chung |
| Ngữ pháp | `grammar.js` | `[câu hỏi, [lựa chọn], vị trí đáp án đúng (từ 0), giải thích]` |
| Bài đọc | `readings.js` | `paras: [["đoạn tiếng Anh","đoạn tiếng Việt"], …]` |
| Bản thu có sẵn | `audio.js` | tên file trên Wikimedia Commons |

- ID thẻ là `deck::slug(từ)`: **đừng đổi chính tả từ hay mã deck cũ**, tiến độ của từ đó sẽ mất.
- Thêm từ ở cuối deck để không xáo trộn các bài 10 từ.
- Câu ngữ pháp nhớ theo vị trí: thêm câu mới vào cuối bài.

## 6. Cấu trúc

- `index.html`: giao diện, thẻ SM-2, quiz, ngữ pháp, đọc, phát âm, đồng bộ Gist
- `account.js`: XP, cấp bậc, Firebase, bảng xếp hạng
- `garden.js`: Vườn nuôi bé (hình SVG)
- `sw.js`, `manifest.webmanifest`, `icons/`: PWA
- `firebase-config.js`, `firestore.rules`: cấu hình và luật bảo mật

## 7. Hạn chế đã biết

- XP tính trên trình duyệt nên người rành kỹ thuật có thể gian lận. Rules chỉ chặn sửa điểm người khác, giảm điểm và cộng quá 3.000 mỗi lần ghi.
- Người ngoài có thể tự tạo tài khoản đăng nhập trống qua Firebase API, nhưng không có hồ sơ do admin tạo thì không đọc được bảng hay ghi dữ liệu.
- Lần mở đầu cần mạng để tải Tailwind, icon và font từ CDN. Sau đó chạy offline, trừ dịch máy, tra từ, YouGlish và bản thu chưa từng nghe.
- Định nghĩa, ví dụ và collocations của 2.602 từ trong `words2.js` do AI (Claude) biên soạn, chưa có giáo viên hiệu đính. Thấy câu nào chưa ổn thì sửa trực tiếp trong file.
- Từ bạn tự thêm mà bỏ trống định nghĩa sẽ được lấy từ dictionaryapi.dev (ghi "từ điển mở"), có thể lệch sắc thái.
- Dịch máy dùng dịch vụ miễn phí, không chính thức, có thể bị giới hạn lượt.
- Hai máy cùng thu một bong bóng khi đều offline thì phần thức ăn đó được tính hai lần. XP xếp hạng không bị ảnh hưởng.
- Trình duyệt chỉ cho lưu khoảng 5 MB; dán nhiều bài báo dài có thể đầy.

## Nguồn dữ liệu

- Danh sách từ BSL, TSL, NGSL: Browne, Culligan & Phillips, CC BY-SA 4.0.
- Phát âm: Wiktionary / Wikimedia Commons, giấy phép theo từng bản thu.
