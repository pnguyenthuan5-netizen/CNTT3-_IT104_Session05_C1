# P3. Bốn cách nhúng phông cho trang câu lạc bộ thơ

## 1. Dự đoán trước khi mở trình duyệt

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (nghiêng giả) | Khoảng 4 tệp (2 phông × 2 gói `vietnamese`, `latin`) | Trước / song song với `style.css` (do thẻ `<link>` đặt ngay trước `css/style.css`) |
| `ban-import` | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (nghiêng giả) | Khoảng 4 tệp | Sau khi `style.css` tải xong (do `@import` nằm bên trong `style.css`) |
| `ban-import-sau` | Georgia / Arial / Arial (nghiêng) | 0 tệp | Không tải (`@import` đứng sau quy tắc `body { ... }` nên không hợp lệ, bị trình duyệt bỏ qua) |
| `ban-moi-kieu` | Merriweather (700) / Source Sans 3 (400) / Source Sans 3 (nghiêng thật) | Khoảng 6 tệp (chỉ tải các kiểu đang dùng trên trang, thêm biến thể nghiêng của Source Sans 3) | Trước / song song với `style.css` |

---

## 2. Kết quả đo thực tế trên trình duyệt (Mức mạng giả lập: Slow 4G)

- **Mức mạng giả lập đã chọn:** **Slow 4G** (chọn tại ô *No throttling* trong thẻ **Network** của Chrome DevTools: độ trễ 150 ms, tải xuống ~1,6 Mbps, tải lên ~750 Kbps).
- **Điều kiện & số lần đo:** Tắt bộ nhớ đệm (*Disable cache*), lọc theo **Font**, theo dõi cột **Waterfall** và **Computed → Rendered Fonts**; mỗi bản được đo **2 lần** độc lập ở mức **Slow 4G**.

| Bản | Phông của `h1` / đoạn văn / câu thơ (Rendered Fonts) | Số tệp phông | CSS của Google tải trước hay sau `style.css` | Mức mạng giả lập (số lần đo) |
|---|---|---|---|---|
| `ban-link` | Merriweather (`Merriweather Light 18pt`, phông mạng) / Source Sans 3 (`Source Sans 3 ExtraLight`, phông mạng) / Source Sans 3 (`Source Sans 3 ExtraLight`, phông mạng, nghiêng giả) | 6 tệp `.woff2` (~153 KB) | Bắt đầu tải **trước / song song** với `style.css` | Slow 4G (2 lần) |
| `ban-import` | Merriweather (`Merriweather Light 18pt`, phông mạng) / Source Sans 3 (`Source Sans 3 ExtraLight`, phông mạng) / Source Sans 3 (`Source Sans 3 ExtraLight`, phông mạng, nghiêng giả) | 6 tệp `.woff2` (~153 KB) | Bắt đầu tải **sau** khi `style.css` tải xong | Slow 4G (2 lần) |
| `ban-import-sau` | `Georgia` (21 ký tự) + `Times New Roman` (3 ký tự) / `Arial` / `Arial` (toàn bộ là phông cục bộ) | 0 tệp | **Không tải** (không phát sinh yêu cầu tới Google Fonts) | Slow 4G (2 lần) |
| `ban-moi-kieu` | Merriweather (`Merriweather Light 18pt`, phông mạng) / Source Sans 3 (`Source Sans 3 ExtraLight`, phông mạng) / Source Sans 3 (`Source Sans 3 ExtraLight`, phông mạng, nghiêng thật) | 9 tệp `.woff2` (~382 KB) | Bắt đầu tải **trước / song song** với `style.css` | Slow 4G (2 lần) |

### Thứ tự Waterfall đo được qua 2 lần (Slow 4G)

- **`ban-link` (Lần 1 & Lần 2):**
  1. `index.html`
  2. CSS của Google Fonts (`css2?family=Merriweather:wght@700...`) và `css/style.css` bắt đầu gần như đồng thời ngay khi phân tích HTML (`css2` được khởi tạo ngay trước `style.css`).
  3. Sau khi CSS của Google tải xong, 6 tệp `.woff2` (3 gói của Merriweather + 3 gói của Source Sans 3) bắt đầu tải song song và hoàn tất toàn bộ.
- **`ban-import` (Lần 1 & Lần 2):**
  1. `index.html`
  2. `css/style.css` tải xong hoàn toàn trước.
  3. Chỉ sau khi `style.css` kết thúc, CSS của Google Fonts mới bắt đầu tải (chuỗi phụ thuộc nối tiếp).
  4. Sau khi CSS của Google tải xong, 6 tệp `.woff2` mới bắt đầu tải.
- **`ban-import-sau` (Lần 1 & Lần 2):**
  1. `index.html`
  2. `css/style.css`
  3. Kết thúc — không có yêu cầu CSS của Google Fonts và không có tệp phông nào được tải.
- **`ban-moi-kieu` (Lần 1 & Lần 2):**
  1. `index.html`
  2. CSS của Google Fonts và `css/style.css` bắt đầu song song (`css2` khởi tạo ngay trước `style.css`).
  3. Sau khi CSS của Google tải xong, 9 tệp `.woff2` bắt đầu tải (3 gói Merriweather + 3 gói Source Sans 3 thường + 3 gói Source Sans 3 nghiêng). Do có các tệp biến thiên nặng hơn (riêng gói Merriweather `latin` nặng ~97,6 KB), thời gian tải xong toàn bộ phông kéo dài hơn đáng kể so với `ban-link` ở cả 2 lần đo.

---

## 3. Giải thích chỗ dự đoán lệch số đo & kết quả trình kiểm CSS

### Chỗ dự đoán lệch so với số đo thực tế

1. **Số tệp phông ở `ban-link` và `ban-import` là 6 tệp thay vì 4 tệp:**
   - Khi dự đoán chỉ tính 2 dải `vietnamese` + `latin` cho mỗi phông (2 × 2 = 4 tệp).
   - Thực tế, CSS từ Google Fonts chia dải `unicode-range` thành `vietnamese`, `latin-ext`, `latin` (đứng theo thứ tự này). Văn bản tiếng Việt trên trang vừa có ký tự thuộc riêng `vietnamese` (như `ạ`, `ộ`,...), vừa có ký tự trùng giữa `vietnamese` và `latin-ext` (như `Đ`, `ă`, `ơ`), và quy tắc `latin-ext` nằm sau `vietnamese` nên trình duyệt cũng khớp và tải luôn gói `latin-ext`. Do đó mỗi phông tải **3 gói** (`vietnamese`, `latin-ext`, `latin`), tổng cộng 2 × 3 = **6 tệp `.woff2`**.
2. **Số tệp phông ở `ban-moi-kieu` là 9 tệp (chứ không tải toàn bộ các độ đậm 300/400/900 hay nghiêng của Merriweather):**
   - Nhờ cơ chế chỉ tải phông khi có chữ thực sự dùng tới kiểu đó trên trang, trình duyệt bỏ qua Merriweather nghiêng (vì `h1`, `h2` không in nghiêng), nhưng tải thêm 3 gói Source Sans 3 nghiêng (`italic`) cho thẻ `blockquote` (`font-style: italic;`), thành 3 + 3 + 3 = **9 tệp**.
   - Tuy chỉ thêm 3 tệp so với `ban-link`, nhưng các tệp Google Fonts trả về ở `ban-moi-kieu` là phông biến thiên (variable font) kích thước lớn hơn nhiều nên tổng dung lượng phông lên tới ~382 KB (gấp ~2,5 lần ~153 KB của `ban-link`).
3. **Phông dự phòng của `h1` ở `ban-import-sau` là `Georgia` kết hợp `Times New Roman`:**
   - Dự đoán ban đầu chỉ nêu `Georgia`, nhưng khi đo Rendered Fonts trên Windows, `Georgia` chỉ vẽ 21 ký tự và thiếu một số ký tự tiếng Việt có dấu trong `"Câu lạc bộ thơ Trăng Non"`, nên trình duyệt tự rơi tiếp sang `Times New Roman` cho 3 ký tự còn lại.
4. **Tên hiển thị trong Rendered Fonts:**
   - Dù CSS sử dụng Merriweather 700 và Source Sans 3 400, mục Rendered Fonts trong DevTools trên Windows ghi tên nội bộ của thực thể phông (`Merriweather Light 18pt` và `Source Sans 3 ExtraLight`), kèm nhãn là phông tải qua mạng (*Network resource*).

### Kết quả kiểm tra `ban-import-sau/css/style.css` bằng trình kiểm CSS (W3C CSS Validator)

Thông báo lỗi từ W3C CSS Validator:

```text
Sorry! We found the following errors (1)
URI : file://localhost/TextArea
8   @import are not allowed after any valid statement other than @charset and @import.
    @import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap');
```

---

## 4. Lựa chọn bản cho câu lạc bộ và lý do

**Bản được chọn:** **`ban-link`**

Hai lý do dựa trên số đo thực tế:

1. **Không bị chuỗi chờ tuần tự như `ban-import` và không bị lỗi bỏ qua phông như `ban-import-sau`:**
   - Số đo Waterfall trên mạng chậm Slow 4G cho thấy `ban-link` bắt đầu tải CSS của Google ngay từ HTML (song song / ngay trước `style.css`, kết hợp sẵn `preconnect`), trong khi `ban-import` phải chờ `style.css` tải xong hoàn toàn rồi mới bắt đầu tải CSS của Google, làm chậm thời điểm bắt đầu tải 6 tệp phông thêm một chặng khứ hồi mạng. Bản `ban-import-sau` thì không tải được phông web nào (0 tệp) do `@import` đặt sau `body { ... }`.
2. **Nhẹ hơn và tải phông xong nhanh hơn hẳn `ban-moi-kieu`, phù hợp cho điện thoại 3G ở quê:**
   - `ban-link` chỉ cần tải **6 tệp** phông (~153 KB) thay vì **9 tệp** (~382 KB) như `ban-moi-kieu`, giảm khoảng 60% dung lượng phông cần truyền tải (trong `ban-moi-kieu`, riêng một tệp Merriweather `latin` đã nặng ~97,6 KB, gấp đôi tệp tương ứng ~48,7 KB của `ban-link`, khiến thời điểm tải xong phông bị kéo dài gấp đôi trên Slow 4G), giúp tiết kiệm dữ liệu di động và hiển thị chữ ổn định sớm hơn trên mạng yếu.
