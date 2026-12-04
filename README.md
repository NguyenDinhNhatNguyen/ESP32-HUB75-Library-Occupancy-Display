# Bảng hiển thị số người trong thư viện (ESP32)

Người thực hiện: Nguyễn Đình Nhật Nguyên (MSSV 23521043), ngành Kỹ thuật Máy tính, Trường Đại học Công nghệ Thông tin (UIT).

Đây là phần giao diện của một hệ thống đếm người ra vào thư viện. Bảng LED đặt ở cổng, cho sinh viên biết trong thư viện đang có bao nhiêu người trên tổng số 50 chỗ và còn vào được hay không.

Bảng thật dùng LED ma trận P5 HUB75. Wokwi chưa giả lập được loại này, nên bản demo chạy trên ma trận NeoPixel 64 x 32 với thư viện FastLED. Phần vẽ chữ số, font và logic hiển thị không phụ thuộc vào loại LED. Khi chuyển sang HUB75 chỉ cần thay thư viện điều khiển LED.

## Bảng hiển thị gì

- Viền xanh dương ở mép trên và mép dưới.
- Số người hiện tại theo dạng `XX/50` ở giữa màn hình. Dưới 50 người thì số màu xanh lá, đủ 50 thì chuyển sang đỏ.
- Khi đủ 50 người, chữ `FULL` màu đỏ nhấp nháy bên dưới.
- Chữ số và chữ cái dùng font 5 x 3 tự định nghĩa trong `main.cpp`, vẽ bằng hàm `drawSprite`.

## Dữ liệu giả lập

Bản demo chưa nối với cảm biến đếm người. Số người được sinh ngẫu nhiên, cứ 300 ms cập nhật một lần:

- Khi chưa đủ 50 người: 70% khả năng thêm một người, 30% khả năng bớt một người, không xuống dưới 0.
- Khi đủ 50 người: Không cho vào thêm, mỗi lần có 30% khả năng một người đi ra.

## Chạy thử trên Wokwi

1. Cài extension Wokwi Simulator và PlatformIO cho VS Code.
2. Mở thư mục dự án bằng PlatformIO rồi build. File `firmware.bin` và `firmware.elf` sẽ nằm trong `.pio/build/esp32dev/`.
3. Mở `diagram.json` và bấm nút chạy của Wokwi.

## Cấu trúc

- `src/main.cpp`: Toàn bộ chương trình (vẽ màn hình, font, sinh dữ liệu).
- `platformio.ini`: Cấu hình board `esp32dev` và thư viện FastLED.
- `diagram.json`: Sơ đồ nối dây cho Wokwi. Dây dữ liệu LED nối chân GPIO 25.
- `wokwi.toml`: Đường dẫn tới firmware cho Wokwi.
