# Backlog

## [Vừa] Relay: báo rate limit bằng mã đóng 4029
Hiện vượt rate limit thì trả HTTP 429 trước khi nâng cấp WebSocket, trình duyệt không biết lý do. Cân nhắc nâng cấp rồi đóng 4029 như Protocol mục 1; thêm test rate limit.

## [Thấp] Relay: test lỗi kết nối
Chưa có test client rớt giữa chừng, bên nhận chậm.

## [Vừa] Encoder: hevc_qsv lỗi trên Intel UHD, chưa thử amf
hevc_qsv mở được nhưng `avcodec_send_frame` trả "Invalid data found" ở cả đường D3D11→QSV lẫn bộ nhớ hệ thống (Intel UHD, 2560x1600). h264_qsv đã zero-copy khi device D3D11 nằm trên GPU Intel. Chưa thử `*_amf`.

## [Vừa] Host: toạ độ input của cửa sổ theo khung DWM, chưa tính phần thu nhỏ/che
Input cửa sổ quy đổi theo `DWMWA_EXTENDED_FRAME_BOUNDS` (đúng vùng WinRT capture, gồm cả thanh tiêu đề) chứ không phải client area. Cửa sổ thu nhỏ thì capture dừng nhưng stream vẫn mở; chưa báo viewer.

## [Thấp] Audio: chưa đồng bộ hình/tiếng, gói im lặng đều đặn
Viewer phát âm thanh theo đồng hồ AudioContext riêng (độ trễ ~60 ms), không khớp `timestampUs` với video. Khi máy im lặng Host vẫn gửi ~50 gói/s (vài byte mỗi gói) để giữ nhịp; có thể bật DTX của Opus.

## [Thấp] Capture: chưa thử trên GPU AMD
`VideoProcessor` tạo enumerator với input = cỡ encoder, còn texture capture có thể lớn hơn (vd 4K → 1080p). NVIDIA và Intel UHD (laptop hybrid, ép bằng GPU preference "Power saving", 2560x1600 → 1280x720/1920x1080, h264_qsv và h264_mf zero-copy) đã chạy tốt; AMD chưa thử, driver có thể từ chối `CreateVideoProcessorInputView`. Nếu lỗi thì tạo enumerator theo cỡ capture. Màn hình gắn vào adapter khác adapter 0 thì WGC tự copy chéo adapter (thêm một lượt qua PCIe).

## [Thấp] Capture: viền vàng có thể vẫn hiện
`IsBorderRequired(false)` cần quyền `GraphicsCaptureAccess` Borderless; app desktop không đóng gói có thể bị từ chối, lỗi đang bị nuốt. Cân nhắc gọi `RequestAccessAsync` và log kết quả.

## [Vừa] Đề xuất: Clipboard hai chiều và truyền file
- **Vấn đề**: giao thức có Control, Video, Input, Audio, Terminal (`src/FocusRemote.Protocol/Enums/Channel.cs`), kênh 5-255 dự trữ. Grep `clipboard|upload|filetransfer` chỉ thấy copy chữ đang chọn trong terminal (`src/FocusRemote.Relay/wwwroot/js/terminal.js:278`). Chưa dán được chữ từ điện thoại sang máy hay lấy file về.
- **Đề xuất**: bước 1: kênh Clipboard, chỉ chữ, có nút gửi/lấy rõ ràng, mặc định tắt giống terminal. Bước 2: kênh File: tải lên một thư mục nhận cố định và tải xuống file được chọn, chia chunk, có huỷ, dùng lại backpressure của `OutboundQueue` để không làm nghẽn video.
- **Vì sao nên làm**: Plan đã chốt Host sẽ thành công cụ remote đa năng từ điện thoại; đây là hai việc hay cần nhất sau terminal.
- **Cỡ việc**: S cho clipboard, M cho file. Rủi ro: chặn path traversal; trình duyệt chỉ cho đọc clipboard khi có thao tác bấm.
- **Ngày ghi**: 2026-12-28

## [Thấp] Đề xuất: CI build, test và đóng gói Host
- **Vấn đề**: có ba project test nhưng không có `.github/workflows`, không có tag hay bản phát hành; Host kèm DLL C++ và ffmpeg nên dựng tay dễ thiếu file.
- **Đề xuất**: workflow Windows build native + .NET, chạy test không cần GPU, đóng zip Host và gói publish Relay theo tag.
- **Vì sao nên làm**: cài Host lên máy khác là mục đích của app.
- **Cỡ việc**: M. Rủi ro: encoder phần cứng không test được trên runner.
- **Ngày ghi**: 2026-12-28
