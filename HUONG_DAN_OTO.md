# YOUTUBE PLAYER bản Ô TÔ (màn hình Android cảm ứng 7 – 14 inch)

Bản riêng cho đầu Android gắn xe: cảm ứng là chính, không cần remote. Cùng mã nguồn với bản TV nhưng là **flavor `car`**:

| | Bản TV | Bản Ô TÔ |
|---|---|---|
| File APK | `youtube-player.apk` | `youtube-player-car.apk` |
| applicationId | `vn.savify.youtubeplayer` | `vn.savify.youtubeplayer.car` |
| Tên app | Youtube Player | Youtube Player Car |

Hai bản cài song song được (dữ liệu tách riêng). Build: đưa cả thư mục lên GitHub → Actions → **Build APK**; mỗi lần build ra cả 2 APK trong Releases.

## Giao diện cảm ứng
- **Tự co theo màn hình**: kích thước nút tính theo dp thật của màn hình (nút chính ≥ ~50dp), chia 2 kiểu bố cục:
  - Màn hình vừa/nhỏ (khoảng 7 – 11 inch, rộng < 1500 đơn vị): **cột trái** là ô tìm kiếm 2 dòng + 2 tab **KẾT QUẢ / HÀNG ĐỢI (n)**; **cột phải** là khung ĐANG PHÁT.
  - Màn hình rộng (12 – 14 inch, ví dụ 1920×720, 1920×1200): giống bản TV, hàng đợi hiện song song với kết quả.
- Khung ĐANG PHÁT: ô video co giãn theo chiều cao màn hình, 6 nút cao 66, **thanh tiến trình chạm/kéo để tua**, thanh âm lượng chạm/kéo (là âm lượng hệ thống).
- Mỗi bài trong kết quả có nút **⋮** hiện sẵn (Yêu thích / Tải / Phát ngay / Hàng đợi / Xem kênh) – không cần giữ ngón tay như "giữ OK" trên TV. Nút tải và nút hàng đợi to hơn.
- Chạm vào **video nhỏ** hoặc nút ⛶ = toàn màn hình.
- Nút tròn **mũi tên xuống** (góc dưới phải danh sách kết quả): bấm để cuộn xuống 1 trang; khi đã gần cuối thì tải thêm video tiếp theo. Cuộn tay gần cuối cũng tự tải thêm.

## Toàn màn hình khi cảm ứng
Chạm 1 lần: hiện thanh điều khiển dưới đáy (lùi 10s, phát/dừng, bài tiếp, tua 10s, âm lượng −/+, **✕ thoát**), tự ẩn sau 4 giây; chạm vùng trống để ẩn/hiện. Phím cứng trên vô lăng/đầu máy (Play/Pause/Next) vẫn dùng được.

## Bấm ổn định
- Nút nhấn sáng lên ngay khi chạm (có phản hồi), không phụ thuộc "tiêu điểm" như TV.
- **Lọc cảm ứng ma / bấm đúp**: cú chạm đến < 120ms sau cú trước, cùng chỗ, bị bỏ qua (màn hình đầu xe rẻ hay bị nhảy cảm ứng).
- Các thao tác dễ gây lỗi khi bấm đúp (thêm bài, bài tiếp, lên/xuống/xoá trong hàng đợi, phát bài trong hàng đợi, phát lại) chỉ nhận 1 lần mỗi 350ms.
- Mỗi lần chạm tính là "có điều khiển" nên không bị tự phóng to giữa chừng.
- **Tự phóng to video mặc định TẮT** trên bản ô tô (an toàn khi lái); bật lại trong Cài đặt nếu muốn.
- Hộp thoại (Danh mục, Tải, Thư viện…) tự giới hạn chiều rộng/cao theo màn hình thấp.

## Lưu ý
- Điều khiển từ điện thoại (QR + web remote) vẫn hoạt động: bật điểm phát Wi-Fi trên điện thoại cho đầu xe, hoặc cùng mạng Wi-Fi.
- Tìm bằng giọng nói cần đầu xe có dịch vụ nhận dạng giọng nói (Google); không có thì dùng bàn phím/QR.
- Mục tiêu bố cục tối thiểu 800×480; nhỏ hơn có thể chật.
