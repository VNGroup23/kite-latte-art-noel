# Latte Art Noel · Kite Coffee & Souvenirs

Chơi: https://vngroup23.github.io/kite-latte-art-noel/

Bản demo mini-game Giáng sinh 2026 cho chuỗi Kite Coffee & Souvenirs. Mỗi ván khoảng 45 giây: người chơi dùng một ngón tay vẽ 3 hình Noel lên mặt ly cà phê muối, matcha kem mặn và bạc xỉu cốt dừa. Vẽ khéo và nhanh để nhận voucher.

> **Bản thử nghiệm:** đang bật chơi không giới hạn lượt (`UNLIMITED_TURNS = true` trong `index.html`). Khi chạy thật đổi thành `false` để quay lại 3 lượt mỗi ngày.

## Chạy thử

Không cần build: mở trực tiếp `index.html` trên trình duyệt, hoặc chạy:

```bash
python3 -m http.server 8765
# rồi mở http://127.0.0.1:8765
```

Game tối ưu cho điện thoại (dọc): kéo một ngón tay để vẽ theo nét chấm, nhấc tay vẽ tiếp cũng được. Trên máy tính giữ chuột trái và kéo, phím `Enter` = Xong, `P` hoặc `Esc` = tạm dừng, `M` = tắt/bật âm.

Link thách đấu (cùng `s` thì ra cùng bộ 3 hình): `index.html?s=12345&c=250&n=Linh`. Seed trong link chỉ dùng cho ván đầu tiên của phiên: sau đó link được làm sạch, banner thách đấu ẩn đi và các ván sau (kể cả "Chơi lại") ra hình ngẫu nhiên, để không ai luyện đi luyện lại một bộ hình để leo bảng.

Giữ ngón tay từ lúc thẻ món hiện rồi kéo sang lúc vẽ vẫn ra mực ngay (không cần nhấc tay đặt lại). Chỉ ngón chạm xuống trong đĩa mới cầm được bút: ngón cầm máy chạm ngoài đĩa bị bỏ qua, còn ngón mới chạm trong đĩa thì giành lấy bút từ ngón cũ.

## Cơ chế

Mỗi ván có 3 ly, độ khó tăng dần. Mỗi ván chọn ngẫu nhiên 1 hình mỗi nhóm, theo `seed` (có thể đặt qua `?s=`).

| Ly | Món | Thời gian | Dung sai | Nét mẫu |
|---|---|---|---|---|
| 1 (dễ) | Cà phê muối | 12 giây | 6u | Luôn hiện, kèm dải dung sai mờ |
| 2 (vừa) | Matcha kem mặn | 12 giây | 5u | Luôn hiện |
| 3 (khó) | Bạc xỉu cốt dừa | 14 giây | 4.5u | Hiện 2.5 giây rồi mờ dần về 15% ("lớp kem tan"). Tạm dừng thì nét mẫu bị giấu hẳn, nên không dùng pause để nhìn nét lâu hơn |

(u = 1/100 cạnh hộp hình vẽ. Mặt ly là hình tròn bán kính 46u.)

**Kho 6 hình:** Cây thông, Kẹo gậy (dễ) · Ngôi sao, Chuông Noel (vừa) · Cánh diều Kite, Bông tuyết (khó).

**Chấm điểm** (cập nhật dần sau mỗi điểm mực, chi phí O(N)):

- `C` (độ phủ) = tỉ lệ điểm mẫu có nét vẽ nằm trong dung sai.
- `A` (độ chính xác) = tỉ lệ điểm mực nằm trong dung sai của nét mẫu. Vẽ ra ngoài mặt ly vẫn tính và là trượt nét.
- `A' = clamp((A − 0.2) / 0.75, 0, 1)`
- Điểm mỗi ly `P = round(100 × C × A')`, từ 0 đến 100.

**Bình sốt:** lượng sốt bằng 1.8 lần độ dài nét mẫu, mỗi đơn vị vẽ tốn 1. Hết sốt thì ly đó kết thúc ("Hết sốt rồi!"). Nhờ vậy tô kín mặt ly chỉ được dưới 15%.

**Kết thúc một ly** khi hết giờ, bấm Xong, hết sốt, hoặc tự xong khi `C ≥ 95%` và `A ≥ 80%`.

**Thưởng nhanh:** xong trước giờ và `P ≥ 60` thì được 2 điểm cho mỗi giây còn lại.

**Sao:** `P ≥ 90` được 3 sao, `≥ 75` được 2, `≥ 55` được 1, dưới 55 là 0.

**Tổng điểm ván** = Σ P + Σ thưởng nhanh (khoảng 0 đến 340).

**Quà theo mốc điểm (ai chơi cũng có quà):** (mốc tạm thời, đã nâng từ 0/140/210/260 vì bản đầu quá dễ: vẽ đều lệch 0.8 lần dung sai vẫn được 95% mỗi ly và vượt 260)

| Điểm | Hạng | Quà | Điều kiện |
|---|---|---|---|
| 0+ | Bông Tuyết | Giảm 10% một đồ uống | Áp dụng mọi size, mọi món |
| 200+ | Ngôi Sao | Nâng size miễn phí + kem mặn | Cho 1 đồ uống bất kỳ |
| 280+ | Cánh Diều | Giảm 25.000đ | Cho hoá đơn từ 99.000đ |
| 320+ | Diều Vàng | Mua 1 tặng 1 đồ uống | Áp dụng cho món trong ván: cà phê muối, matcha kem mặn, bạc xỉu cốt dừa |

Hạn dùng voucher đến 15.01.2027. Mã dạng `KITE-XXX-XXX`. Quà lớn: Top 3 mỗi tuần ở Hà Nội và Đà Nẵng nhận bộ quà lưu niệm Kite (cốc Đông Hồ, phin, nến thơm), xếp theo điểm.

**Lượt chơi:** 3 lượt miễn phí mỗi ngày, +1 lượt cho mỗi hoá đơn (quét QR), +1 lượt khi chia sẻ (1 lần/ngày), chỉ cộng khi chia sẻ xong thật (`navigator.share` hoàn tất) hoặc khi người chơi tự bấm "Tải ảnh" / "Chép kết quả" trong sheet dự phòng. Ảnh chia sẻ được dựng sẵn khi hiện kết quả để gọi `navigator.share` ngay trong lúc chạm (iOS/WKWebView mất quyền chia sẻ nếu phải chờ). Mỗi số điện thoại nhận tối đa 1 voucher mỗi ngày, giữ hạng cao nhất.

Các thông số (thời gian, dung sai, mốc điểm, hệ số sốt, độ lệch đầu bút trên cảm ứng...) nằm trong đối tượng `CONFIG` ở đầu phần script của `index.html`.

## Giới hạn của bản demo

- Tất cả dữ liệu (lượt chơi, điểm, voucher) chỉ lưu trong `localStorage` của trình duyệt (tiền tố `kiteLatte_`), không gửi đi đâu. Nếu trình duyệt chặn `localStorage` thì giữ tạm trong RAM, đúng trong cùng phiên chơi.
- Bảng xếp hạng dùng tên mẫu.
- Mã voucher và QR chỉ để minh hoạ.
- Nút "quét QR hoá đơn" chỉ giả lập.
- Link thách đấu không ký: điểm trong link chỉ để khoe, không dùng để cấp voucher.
- Mốc điểm, quà và câu chữ là đề xuất, cần Kite duyệt.
- Mốc điểm (`CONFIG.tiers`) chưa được hiệu chỉnh bằng người chơi thật. Mục tiêu đề ra: khoảng 60% đạt Ngôi Sao, 30% đạt Cánh Diều, dưới 10% đạt Diều Vàng. Cần chơi thử nội bộ rồi chỉnh.
- Log playtest: mỗi ván ghi vào `localStorage` khoá `kiteLatte_log` (tối đa 300 ván): điểm, hạng, và với từng ly: hình, P, C, A, số giây, thưởng nhanh, lý do kết thúc. Mở `index.html?log=1` rồi vào "Thể lệ & quà" sẽ thấy nút "Xuất log playtest (CSV)" (tải file và chép vào clipboard) và nút "Đặt lại dữ liệu demo" (chỉ hiện ở link này). Nút đặt lại cũng xoá log, nên xuất trước khi đặt lại.

## Việc cần làm để chạy thật

1. **Backend:** cấp lượt chơi, nhận nét vẽ (mảng điểm) để chấm lại phía server, cấp và đối soát voucher tại POS.
2. **Đăng nhập & CRM:** xác thực bằng OTP số điện thoại hoặc Zalo, gắn với Zalo OA của Kite. Có thể đóng gói thành Zalo Mini App.
3. **QR hoá đơn / tay cầm ly** để cộng lượt.
4. **Pháp lý:** bản này là game kỹ năng, quà theo mốc ai cũng có, đã bỏ phiếu bốc thăm cốc gốm Đông Hồ của bản cũ. Vẫn là khuyến mại (phiếu giảm giá) nên có thể phải thông báo Sở Công Thương trước khi chạy (Nghị định 81/2018, sửa bởi Nghị định 128/2024 và Nghị định 239/2026). Giải top tuần là thi kỹ năng, nhờ pháp chế xác nhận. Nếu sau này thêm bốc thăm thì phải đăng ký Sở hoặc Bộ Công Thương.

## Công nghệ

Một file HTML duy nhất: HTML5 Canvas, JavaScript thuần, WebAudio cho âm thanh. Font Glory lấy từ Google Fonts. Không có dependency.
