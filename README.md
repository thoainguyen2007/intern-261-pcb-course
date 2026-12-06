# Robot PCB – Bo mạch điều khiển robot STM32F407

## 1. Tổng quan

Robot PCB là dự án thiết kế phần cứng điều khiển robot bốn bánh trên nền vi điều khiển STM32F407VETx, sử dụng KiCad 10. Dự án tích hợp các khối điều khiển động cơ, đọc encoder, cảm biến dò đường, cảm biến quán tính, đo khoảng cách và giao tiếp ngoại vi trên PCB 4 lớp.

## 2. Các khối chức năng

| Khối | Linh kiện / giao tiếp | Chức năng |
|---|---|---|
| Vi điều khiển | STM32F407VETx, thạch anh 8 MHz | Xử lý tín hiệu và điều khiển robot |
| Nguồn | Pin LiPo 3S, LM2596S-5, AMS1117-3.3 | Cấp nguồn động cơ, tạo nguồn 5 V và 3,3 V; giám sát điện áp pin qua BATTERY_ADC |
| Điều khiển động cơ | 4 × DRV8871DDA | Điều khiển bốn động cơ DC qua các tín hiệu M1_IN1…M4_IN2 |
| Encoder | 4 đầu nối encoder A/B | Đọc phản hồi chuyển động của bốn bánh |
| Cảm biến dò đường | 5 kênh, LM393 | Tiếp nhận và so sánh tín hiệu cảm biến |
| IMU | MPU-6050, I2C | Thu nhận dữ liệu gia tốc và vận tốc góc |
| ADC ngoài | ADS1220xPW, SPI | Thu nhận tín hiệu analog qua bộ ADC 24 bit |
| CAN | MCP2515, SN65HVD230 | Giao tiếp CAN qua bộ điều khiển SPI và transceiver |
| Ethernet | W5500, RJ45, thạch anh 25 MHz | Giao tiếp mạng Ethernet qua SPI |
| Bluetooth | HC-05, UART | Giao tiếp không dây |
| Siêu âm | LM324, MAX232, mạch TX/RX | Khối phát và thu tín hiệu siêu âm |
| LCD | Đầu nối FPC, tín hiệu SPI | Kết nối màn hình ngoài |
| Nút nhấn và LED | MODE, START/STOP, LED_RUN, LED_ERROR | Điều khiển và hiển thị trạng thái |
| Nạp và debug | STM32F103C8Tx, USB Micro-B, SWD | Khối ST-LINK tích hợp theo thiết kế schematic |

## 3. Thông số PCB

| Thông số | Giá trị thiết kế |
|---|---|
| Phần mềm | KiCad 10.0 |
| Số lớp đồng | 4 |
| Kích thước theo Edge.Cuts | 112,675 × 87,950 mm |
| Độ dày bo | 1,6 mm |
| Vật liệu điện môi | FR4 |
| Độ dày đồng mỗi lớp | 35 µm |
| Số footprint trong file PCB | 261 |
| Số via | 227 |
| Clearance mặc định | 0,2 mm |
| Khoảng cách đồng đến mép bo theo báo cáo DRC | 0,5 mm |

### Phân bố lớp đồng

| Lớp | Bố trí trong thiết kế |
|---|---|
| F.Cu | Linh kiện, đường mạch và vùng đồng GND |
| In1.Cu | Vùng đồng GND |
| In2.Cu | Vùng đồng +3.3V |
| B.Cu | Linh kiện, đường mạch và vùng đồng GND |

### Quy ước đi dây (Net Classes)

| Nhóm | Độ rộng track | Đường kính via | Lỗ khoan |
|---|---:|---:|---:|
| Default | 0,2 mm | 0,6 mm | 0,3 mm |
| POWER (+5V) | 0,5 mm | 0,8 mm | 0,4 mm |
| MOTOR (V_MOTOR) | 1,5 mm | 1,0 mm | 0,5 mm |

Các giá trị trên là thông số thiết lập trong project, không phải kết quả xác nhận khả năng chịu dòng hoặc khả năng gia công thực tế.

## 4. Cấu trúc dự án

| File | Nội dung |
|---|---|
| `Robot_PCB_V2.kicad_pro` | File project và cấu hình thiết kế |
| `Robot_PCB_V2.kicad_sch` | Schematic tổng, liên kết các sheet chức năng |
| `Robot_PCB_V2.kicad_pcb` | Layout PCB 4 lớp |
| `boot0.kicad_sch` | STM32F407, reset, BOOT0 và thạch anh |
| `nguon.kicad_sch` | Khối nguồn |
| `driver_1.kicad_sch` | Bốn kênh điều khiển động cơ |
| `encoder_1.kicad_sch` | Bốn kênh encoder |
| `untitled.kicad_sch` | Khối SENSOR_LINE, năm kênh cảm biến |
| `IMU.kicad_sch` | MPU-6050 |
| `adc.kicad_sch` | ADC ngoài |
| `can.kicad_sch` | CAN |
| `ethernet.kicad_sch` | Ethernet |
| `hc05.kicad_sch` | Bluetooth |
| `hcsr04.kicad_sch` | Khối siêu âm |
| `LCD.kicad_sch` | Kết nối màn hình |
| `button.kicad_sch` | Đầu nối LED trạng thái |
| `LED.kicad_sch` | Đầu nối nút nhấn |
| `ONBOARD_STLINK.kicad_sch` | Khối nạp và debug |
| `DRC.rpt` | Báo cáo kiểm tra quy tắc thiết kế |

Bản lưu trữ còn có các sheet `driver_2`–`driver_4`, `encoder_2`–`encoder_4` và `thach_anh`; các file này không được tham chiếu trực tiếp từ schematic tổng hiện tại.

## 5. Hướng dẫn mở dự án

1. Tải hoặc clone repository về máy.
2. Mở `Robot_PCB_V2.kicad_pro` bằng KiCad 10.
3. Mở Schematic Editor để xem các khối chức năng.
4. Mở PCB Editor để xem layout, nhấn `Alt + 3` để xem mô hình 3D.
5. Chạy ERC, DRC và kiểm tra đồng bộ schematic–PCB trước khi xuất Gerber.



## 7. Tài liệu tham khảo

- `um1472-discovery-kit-with-stm32f407vg-mcu-stmicroelectronics.pdf` – tài liệu STM32 Discovery đi kèm project.
- Datasheet của các linh kiện sử dụng trong thiết kế.
