# IT012 Lab 06

Đậu Anh Dũng · 25520350 · CNTT.1

Mở từng tệp trong thư mục `asm` bằng MARS 4.4. Trong **Settings**, bật **Permit extended (pseudo) instructions and formats** và **Initialize Program Counter to global 'main' if defined**. Tắt **Delayed branching** và **Popup dialog for input syscalls**. Dùng **F3** để assemble, **F5** để chạy.

- **TN1**. Trong Run I/O, nhập lần lượt `-5`, `501` và `175`. Hai lần đầu bị từ chối, lần cuối in `Muc 4 - Xau`.
- **TN2**. Chạy để xem cực đại của cả ngày, 8 giờ đầu và 12 giờ cuối. Lần thứ ba in chỉ số tương đối trong mảng con.
- **TN3**. Mảng đã dùng dữ liệu cá nhân cho D = 0, với `aqi[8] = 165`. Reset hoặc assemble lại trước mỗi lượt chạy. Để xem stack frame, đánh dấu **Bkpt** tại lệnh đầu của `aqi_level` và chọn **current $sp** trong **Data Segment**.

Có thể chạy từ dòng lệnh bằng `java -jar Mars4_4.jar nc sm asm/IT012_Lab06_25520350_TN3.asm`.
