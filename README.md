# The True Value Calculator

> Think twice before you swipe. / Suy nghĩ kỹ trước khi chốt đơn.

A small web page that turns a price tag into something you actually feel: hours of work, cost per use, and cost per day. Type in what the thing costs, see what it really costs you, then decide.

Một trang web nhỏ biến giá tiền thành thứ bạn cảm nhận được: số giờ làm việc, chi phí mỗi lần dùng và chi phí mỗi ngày. Nhập giá món đồ, xem nó thật sự tốn của bạn bao nhiêu, rồi hãy quyết định.

## Features / Tính năng

- **Hours-to-Earn**: how many hours you have to work to pay for the item (price ÷ hourly wage).
  *Số giờ làm việc*: bạn phải làm bao nhiêu giờ mới đủ tiền mua (giá ÷ lương theo giờ).
- **Cost-Per-Use**: what you pay each time you use or wear it (price ÷ estimated uses).
  *Chi phí mỗi lần dùng*: mỗi lần dùng hoặc mặc tốn bao nhiêu (giá ÷ số lần dùng ước tính).
- **Cost-Per-Day**: the daily "subscription fee" of owning it (price ÷ lifespan in days).
  *Chi phí mỗi ngày*: "phí thuê bao" hằng ngày để sở hữu món đồ (giá ÷ số ngày sử dụng).
- **Final Verdict**: record whether you still want to buy it. Only the decision and the number of calculations are sent to Firebase. No prices or personal data.
  *Quyết định cuối cùng*: ghi lại bạn còn muốn mua hay không. Chỉ quyết định và số lần tính được gửi lên Firebase, không có giá tiền hay dữ liệu cá nhân.
- Light / dark mode — *Chế độ sáng / tối*
- English / Vietnamese — *Tiếng Anh / tiếng Việt*
- Numbers get thousands separators as you type (`1 500 000`) — *Số tự thêm dấu phân cách hàng nghìn khi gõ*

## Run it / Chạy thử

It's one static file, with no build step and no dependencies to install.

Chỉ có một file tĩnh, không cần build hay cài thư viện.

```bash
# open directly / mở trực tiếp
start index.html        # Windows
open index.html         # macOS

# or serve it locally / hoặc chạy server cục bộ
npx serve .
```

## Tech / Công nghệ

Plain HTML, CSS and JavaScript in a single `index.html`. Firebase Realtime Database (compat SDK 9.17.1) stores the anonymous decision stats.

HTML, CSS và JavaScript thuần trong một file `index.html`. Firebase Realtime Database (compat SDK 9.17.1) lưu thống kê quyết định ẩn danh.

## Roadmap / Lộ trình

Planned for the rewrite / Dự định cho bản viết lại:

- [ ] One shared price input instead of typing the price three times
  *Một ô nhập giá dùng chung, không phải gõ giá ba lần*
- [ ] Support monthly salary, not just an hourly wage, and convert to work days and months too
  *Hỗ trợ lương tháng, không chỉ lương theo giờ, và quy đổi ra ngày công, tháng công*
- [ ] Fun comparisons (how many cups of coffee or bowls of phở is this?)
  *So sánh vui (bằng bao nhiêu ly cà phê, bao nhiêu tô phở?)*
- [ ] Keep results on screen when switching language
  *Giữ kết quả trên màn hình khi đổi ngôn ngữ*
- [ ] Remember theme and language with `localStorage`
  *Nhớ giao diện và ngôn ngữ bằng `localStorage`*
- [ ] Store timestamps as ISO / server timestamps so the stats can be sorted
  *Lưu thời gian dạng ISO / server timestamp để sắp xếp thống kê được*
- [ ] Lock down Firebase Security Rules (write-only, validated fields)
  *Siết Firebase Security Rules (chỉ ghi, kiểm tra dữ liệu từng trường)*
- [ ] Split CSS and JS out of `index.html`
  *Tách CSS và JS ra khỏi `index.html`*
- [ ] Small stats page showing the Buy vs Abandon ratio
  *Trang thống kê nhỏ hiển thị tỉ lệ Mua / Bỏ*

## Acknowledgements

Co-authored with Claude (Anthropic).
