# HuongDan_NguyenDinhTu


> **Ý nghĩa của repo:** đây là nơi tập hợp tiến trình nghiên cứu và phát triển một hệ thống chuyển động/laser thử nghiệm cho hướng đề tài SLS — gồm firmware nhúng, công cụ gửi lệnh từ máy tính, ghi chú tiến độ và bài báo tham khảo. Repo không chỉ là một ứng dụng, cũng chưa chứng minh toàn bộ máy SLS đã hoàn thiện hay được kiểm định. `Code/2_axis` là firmware XY mới nhất trong cây thư mục chính; các project còn lại là prototype/thử nghiệm hoặc snapshot lịch sử.

## Mục lục

- [1. Bức tranh tổng thể](#1-bức-tranh-tổng-thể)
- [2. Cấu trúc repository](#2-cấu-trúc-repository)
- [3. Các chương trình trong `Code/`](#3-các-chương-trình-trong-code)
- [4. Firmware XY chính: `2_axis`](#4-firmware-xy-chính-2_axis)
- [5. Giao thức G-code và UART của `2_axis`](#5-giao-thức-g-code-và-uart-của-2_axis)
- [6. GUI gửi UART và file TAP](#6-gui-gửi-uart-và-file-tap)
- [7. Ghi chú, bản lưu theo buổi và tài liệu tham khảo](#7-ghi-chú-bản-lưu-theo-buổi-và-tài-liệu-tham-khảo)
- [8. Cài đặt, chạy thử và nạp firmware](#8-cài-đặt-chạy-thử-và-nạp-firmware)
- [9. Luồng đọc mã gợi ý](#9-luồng-đọc-mã-gợi-ý)
- [10. Việc cần xác minh trước khi dùng máy](#10-việc-cần-xác-minh-trước-khi-dùng-máy)
- [11. Thuật ngữ nhanh](#11-thuật-ngữ-nhanh)

## 1. Bức tranh tổng thể

Repository lưu các thành phần của một đề tài điều khiển hệ thống chuyển động dùng trong nghiên cứu SLS:

1. **Firmware STM32** để điều khiển động cơ bước, nhận lệnh qua UART, đọc công tắc hành trình và điều khiển đầu ra laser.
2. **Ứng dụng desktop Python** để gửi lệnh trực tiếp hoặc truyền file G-code/TAP qua cổng serial.
3. **Nhật ký làm việc và bản mã theo từng buổi** để theo dõi quá trình từ nghiên cứu SLS, thử nghiệm máy, đến điều khiển XY và tích hợp GUI.
4. **Tài liệu PDF tham khảo** về SLS, vật liệu, thiêu kết, laser và các chủ đề sản xuất bồi đắp.

Đây là một kho làm việc/tổng hợp theo quá trình, không phải một dự án duy nhất có một cấu hình build chung. Trong `Code/` có nhiều firmware thử nghiệm khác nhau; nên bắt đầu từ `Code/2_axis` nếu muốn xem bộ điều khiển XY phát triển nhất hiện được lưu ở thư mục chính. Các thư mục theo buổi trong `Metting_Note/` là bản lưu lịch sử, không nên mặc định chúng đồng nhất với mã hiện tại.

### Repo này dùng để làm gì?

- **Hiểu mục tiêu kỹ thuật:** tạo bộ điều khiển chuyển động bằng STM32, nhận chương trình lệnh qua UART, điều khiển stepper XY (và trong prototype khác có trục Z/rotary), đọc endstop và phát tín hiệu điều khiển laser.
- **Thử nghiệm/tích hợp:** dùng GUI Python để kết nối serial, gửi cấu hình, kiểm tra lệnh thủ công hoặc truyền file TAP/G-code; dùng firmware thử PWM để tách riêng kiểm tra timer.
- **Lưu tri thức và tiến độ:** dùng DOCX/PPTX trong `Metting_Note/` ghi lại các buổi hướng dẫn, thử nghiệm, bản thảo khóa luận và các phiên bản source tại những mốc khác nhau.
- **Tra cứu nền tảng SLS:** dùng PDF trong `Ref_docs/` làm nguồn đọc về vật liệu, cơ chế thiêu kết, laser và thông số quy trình. Tài liệu tham khảo không phải thư viện mà chương trình tự nạp.

Luồng hệ thống dự kiến khi chạy bộ điều khiển XY:

```text
File TAP/G-code hoặc thao tác trên GUI
                 │ USB-UART (USART1, 115200 8N1)
                 ▼
     STM32F103: nhận dòng → phân tích → xếp FIFO
                 │
       ┌─────────┴─────────┐
       ▼                   ▼
 TIM2 + GPIO          TIM1_CH1 / PA8
 xung step XY         tín hiệu điều khiển laser
       │                   │
       ▼                   ▼
 Driver động cơ       Mạch driver laser phù hợp
       │
       ▼
 Cơ cấu XY + endstop
```

Sơ đồ là cách hiểu kiến trúc theo source/config hiện có, không phải sơ đồ điện. Các nguồn công suất, driver, liên động và chi tiết đấu dây cần lấy từ phần cứng thực tế.

### Chọn điểm bắt đầu theo nhu cầu

| Muốn làm gì? | Mở các tệp này trước |
|---|---|
| Hiểu toàn bộ dự án nhanh | README này → nhật ký Buổi 1–9 → `Code/2_axis/2_axis.ioc` → `Code/2_axis/Core/Src/main.c` |
| Xem chuyển động XY, endstop, UART, laser | `Code/2_axis/Core/Src/main.c` và `Code/2_axis/2_axis.ioc` |
| Xem prototype có thêm Z/rotary | `Code/3-Axis_CTRL_CubeIDE_F103/Core/Src/main.c`, `stepper_v3_F103.c`, `UART_parser.c` |
| Chỉ thử PWM | `Code/Test_PWM/Core/Src/main.c` và `Code/Test_PWM/Test_PWM.ioc` |
| Gửi file từ máy tính | `Code/UART_Sender/GUI_UART_Sender/main.py`, rồi `tap_file_sender.py` và `serial_manager.py` |
| Đọc đề tài và quá trình làm | DOCX/PPTX trong `Metting_Note/` theo thứ tự buổi |
| Tìm bài báo | `Ref_docs/`; mở PDF để xác minh thư mục/bài báo và trích dẫn |

## 2. Cấu trúc repository

```text
.
├── README.md
├── Code/
│   ├── 2_axis/                         # Firmware STM32F103 điều khiển XY + laser
│   ├── 3-Axis_CTRL_CubeIDE_F103/        # Prototype điều khiển XY và trục Z/rotary
│   ├── Test_PWM/                       # Firmware thử PWM trên TIM1
│   └── UART_Sender/
│       ├── test_UART.py                # Bản gửi TAP qua serial dạng CLI
│       └── GUI_UART_Sender/            # Ứng dụng desktop PySide6
├── Metting_Note/                       # Biên bản, bản thảo và snapshot theo buổi
└── Ref_docs/                           # 58 PDF tham khảo về SLS/AM và vật liệu
```

Mỗi dự án STM32 có cấu trúc CubeIDE/CubeMX quen thuộc: `Core/Inc`, `Core/Src`, `Core/Startup`, `Drivers/`, tệp `.ioc`, cấu hình IDE và `Debug/`. Thư viện CMSIS và STM32 HAL được đặt kèm từng project.

**Lưu ý về nội dung Git:** các thư mục `Debug/` hiện có cả tệp build sinh tự động (`.o`, `.d`, `.elf`, `.hex`, `.map`, `.list`, …), và các snapshot lịch sử có bản sao thư viện HAL. Không xem các tệp build này là nguồn mã chính; khi cần hiểu/chỉnh firmware, ưu tiên `Core/Src`, `Core/Inc` và `.ioc`. Một số thư mục Python cũng có `__pycache__`/`.pyc` đã được lưu trong repository.

### Cách mở và xem nội dung

- **Xem README/source nhanh:** mở repository bằng VS Code hoặc editor văn bản; `.c`, `.h`, `.py`, `.ioc`, `.txt`, `.ini` đều là tệp văn bản. Khi tìm firmware, mở đúng project trong `Code/`, không mở nhầm bản nằm dưới `Metting_Note/Buoi.../Code/`.
- **Xem cấu hình chân:** mở tệp `.ioc` bằng STM32CubeIDE/CubeMX để thấy sơ đồ pin/peripheral; có thể đọc như văn bản nhưng IDE trực quan hơn. Source `main.c` cho biết ứng dụng thật dùng những cấu hình đó ra sao.
- **Xem GUI:** chạy `main.py` theo hướng dẫn ở mục 6; nếu chỉ muốn đọc source, bắt đầu ở `main.py` và lần theo import sang các module khác.
- **Xem nhật ký/bản thảo:** mở `.docx` bằng Microsoft Word/LibreOffice Writer và `.pptx` bằng PowerPoint/LibreOffice Impress.
- **Xem tài liệu nghiên cứu:** mở `.pdf` bằng trình đọc PDF. Tên file trong `Ref_docs/` không phải danh mục thư mục đã chuẩn hóa.
- **Không cần mở để hiểu ứng dụng:** `Drivers/` là thư viện CMSIS/HAL của ST; `Debug/` là output build, không phải phần logic ứng dụng. Chỉ đọc chúng khi cần đào sâu HAL, linker hoặc lỗi build.

**Chọn source hay snapshot?** `Code/` là nơi đặt project hiện hành trong cây thư mục gốc. Những đường dẫn như `Metting_Note/Buoi8_20261106/Code/...` là bản sao chụp ở thời điểm buổi họp; nếu thấy khác nhau, hãy xem ngày, diff nội dung và lấy source ở `Code/` làm điểm xuất phát để làm việc — không coi snapshot tự động là bản mới hơn.

## 3. Các chương trình trong `Code/`

### 3.1 `Code/2_axis` — bộ điều khiển XY

Firmware cho **STM32F103C8T6**, sinh bằng STM32CubeIDE/CubeMX. Phần ứng dụng trong `Core/Src/main.c` là bộ điều khiển XY dựa trên lệnh dạng G-code, có hàng đợi lệnh, nội suy đường thẳng bằng thuật toán Bresenham, profile tăng/giảm tốc, homing bằng bốn endstop, điều khiển laser PWM/PFM và cấu hình runtime qua UART.

Các thành phần ứng dụng đáng đọc:

- `Core/Src/main.c`: parser lệnh, cấu hình máy, hàng đợi, xử lý UART, vận hành timer chuyển động và laser.
- `Core/Inc/main.h`: khai báo chân/tên tín hiệu và giao diện HAL của project.
- `Core/Src/stm32f1xx_it.c`: các interrupt handler được CubeMX tạo.
- `2_axis.ioc`: cấu hình chip, chân GPIO, timer, USART và clock; đây là tài liệu quan trọng để đối chiếu pinout.

### 3.2 `Code/3-Axis_CTRL_CubeIDE_F103` — prototype XY + Z

Một hướng triển khai khác trên STM32F103. Đây là prototype có XY và một trục Z/rotary, không phải cùng firmware với bộ điều khiển XY ở mục trên. Trong `main.c`, `G0` được dùng để gọi homing (khác nghĩa G0 rapid thông thường); `G1` thực hiện di chuyển XY/Z, còn G2/G3 được phân nhánh để gọi hàm cung trong module stepper. Mã được chia nhỏ hơn:

- `Core/Src/main.c`: vòng lặp ứng dụng, đọc lệnh UART, nút bấm, chế độ chạy và điều phối lệnh.
- `Core/Src/UART_parser.c` + `Core/Inc/UART_parser.h`: ring buffer UART và ghép byte thành command.
- `Core/Src/stepper_v3_F103.c` + `Core/Inc/stepper_v3_F103.h`: chuyển động XY, homing, cung tròn G2/G3 trong module stepper, và chuyển động trục Z/rotary.
- `3-Axis_CTRL_CubeIDE_F103.ioc` và tệp `.txt`: cấu hình pin/peripheral của project.

Header hiện khai báo hệ số `STEPS_PER_MM_X/Y = 1275` và `Z_STEPS_PER_DEGREE = 160`. Đây là thông số được hard-code của prototype, cần kiểm tra lại với cơ cấu máy thực tế trước khi chạy. Bộ điều khiển G-code trong `main.c` có hành vi riêng; việc module stepper có hàm cung tròn không đồng nghĩa mọi firmware trong repository đều hỗ trợ G2/G3.

### 3.3 `Code/Test_PWM` — thử đầu ra PWM

Project nhỏ dùng để thử tạo PWM trên TIM1_CH1 (PA8 theo `.ioc`). Đọc `Core/Src/main.c` và `Test_PWM.ioc` nếu cần kiểm tra cấu hình timer/đầu ra trước khi xem phần laser của firmware XY. Đây là project kiểm thử riêng, không phải chương trình điều khiển máy hoàn chỉnh.

### 3.4 `Code/UART_Sender` — công cụ phía máy tính

- `test_UART.py`: script dòng lệnh cơ bản, tự tìm cổng serial, đọc file G-code/TAP, gửi từng dòng rồi chờ phản hồi.
- `GUI_UART_Sender/`: GUI đầy đủ hơn, gồm các tab cấu hình firmware, gửi file TAP và terminal UART.

## 4. Firmware XY chính: `2_axis`

### 4.1 Phần cứng và chân theo cấu hình hiện lưu

Thông tin dưới đây đọc từ `Code/2_axis/2_axis.ioc`; hãy đối chiếu với board và sơ đồ đấu dây thật trước khi kết nối.

| Tín hiệu | Chân STM32 | Vai trò cấu hình |
|---|---:|---|
| X pulse / direction | PA1 / PA2 | Xung bước và chiều trục X |
| Y pulse / direction | PA3 / PA4 | Xung bước và chiều trục Y |
| Laser PWM | PA8 (TIM1_CH1) | Đầu ra PWM điều khiển laser/driver laser |
| USART1 TX / RX | PA9 / PA10 | Giao tiếp với GUI/host |
| MIN_X / MAX_X | PB12 / PB13 | Công tắc hành trình trục X |
| MIN_Y / MAX_Y | PB14 / PB15 | Công tắc hành trình trục Y |
| Clock ngoài | PD0 / PD1 | HSE theo cấu hình CubeMX |
| SWD | PA13 / PA14 | Nạp và debug |

Cấu hình `.ioc` đặt clock hệ thống ở 72 MHz, USART1 bất đồng bộ và dùng TIM2 cho bộ phát nhịp bước. `MX_USART1_UART_Init()` trong source hiện đặt UART ở **115200 baud, 8 data bit, không parity, 1 stop bit (8N1)**; GUI cũng mặc định 115200 baud. Các tham số cơ khí/logic vận hành chính được khai báo trong `main.c`, không phải toàn bộ đều được lưu bền sau khi tắt nguồn.

### 4.2 Mô hình xử lý

- UART nhận byte qua interrupt; dữ liệu được đưa vào raw FIFO rồi ghép thành dòng lệnh trong vòng lặp chính.
- Parser chuyển các lệnh chuyển động/cấu hình thành cấu trúc command và đưa vào FIFO (kích thước khai báo `QUEUE_SIZE = 16`, FIFO dùng một vị trí để phân biệt đầy/rỗng).
- Vòng lặp chính lấy lệnh; timer interrupt tạo các xung bước. Hai trục chạy phối hợp theo Bresenham, còn profile vận tốc được cấu hình theo gia tốc và tần số đích.
- Endstop hoặc timeout homing sẽ dừng/chặn chuyển động và xử lý hàng đợi; lệnh `0` thực hiện dừng khẩn cấp/xóa hàng đợi.
- TIM1_CH1 phát tín hiệu laser. Laser có hai kiểu cấu hình trong firmware: chế độ tần số với duty mặc định, và chế độ duty + tần số.
- Một số biến giám sát được để ở phạm vi global nhằm xem qua STM32CubeMonitor; trạng thái cũng có thể truy vấn qua UART.

### 4.3 Giá trị mặc định đọc từ mã

| Tham số | Mặc định trong `main.c` |
|---|---:|
| Số bước/vòng X, Y | 1600 steps/rev |
| Bước vít me | 1 mm/rev |
| Suy ra bước/mm X, Y | 1600 steps/mm |
| Tần số khởi động | 200 Hz |
| Tần số mặc định G1 | 1000 Hz |
| Tần số mặc định G0 | 2500 Hz |
| Tần số homing | 500 Hz |
| Tần số bước tối đa | 8000 Hz |
| Gia tốc | 4000 steps/s² |
| Giới hạn tọa độ | ±10000 mm trong cấu hình hiện tại |
| Laser mode mặc định | Mode 1, duty 70%, tần số ban đầu 0 Hz |

Các con số này là giá trị phần mềm, không phải thông số đã được xác nhận an toàn cho cơ cấu/driver/laser. Kiểm tra lại vít me, microstep, cực tính DIR, dòng driver, giới hạn hành trình và phần cứng laser trước khi đưa vào sử dụng.

## 5. Giao thức G-code và UART của `2_axis`

Firmware nhận lệnh dạng ASCII kết thúc bằng `LF` hoặc `CR` (GUI có tùy chọn kiểu kết thúc dòng). Bộ parser chấp nhận chữ hoa/thường ở nhiều lệnh; ví dụ dưới đây viết hoa để dễ đọc.

### 5.1 Các lệnh chuyển động

| Lệnh | Ý nghĩa trong firmware hiện tại |
|---|---|
| `G0 X... Y...` | Chuyển động nhanh theo tọa độ XY; tần số mặc định lấy từ tham số G0. |
| `G1 X... Y...` | Chuyển động tuyến tính theo XY; dùng tần số modal `F`/G1. |
| `G90` | Chọn tọa độ tuyệt đối. |
| `G91` | Chọn tọa độ tương đối. |
| `G21` | Chọn/ghi nhận đơn vị mm (tọa độ trong firmware được hiểu là mm). |
| `G28`, `$H` hoặc `HOME` | Đưa lệnh homing vào hàng đợi, hướng về MIN_X và MIN_Y. |
| `F<number>` | Đặt tần số bước chuyển động; firmware giới hạn theo `min_step_freq` và `max_step_freq`. Đây là Hz xung bước, không phải feed rate mm/phút chuẩn của nhiều bộ điều khiển CNC. |
| `0` | Dừng khẩn cấp và xóa hàng đợi. |

Firmware XY trong `Code/2_axis` **không hỗ trợ nội suy cung G2/G3**. Parser cũng từ chối tham số cung `I`, `J`, `R`. Nếu cần cung tròn, đó là phần cần đánh giá riêng ở prototype `3-Axis_CTRL_CubeIDE_F103`, không nên suy ra khả năng từ tên hàm hoặc các snapshot khác.

Ví dụ luồng cơ bản:

```text
$0
G21
G90
G1 F1000
G1 X10 Y5
$S
```

### 5.2 Điều khiển laser

- `LAZE1` hoặc `LASER1`: Mode 1 (PFM), tham số `S` là tần số Hz, duty mặc định 70%.
- `LAZE2` hoặc `LASER2`: Mode 2 (PWM + PFM), `S` có dạng `S<duty phần trăm>,<tần số Hz>`; ví dụ `S10,1000`.
- `M5`: tắt xung laser.
- `S0`: có thể dùng để tắt laser trong Mode 2. Trong Mode 1, `S` mang ý nghĩa tần số.
- Tần số laser được kiểm tra trong khoảng 0–100000 Hz; duty Mode 2 trong khoảng 0–100%.

Ví dụ:

```text
LAZE1
S1000
M5
LAZE2
S10,1000
M5
```

Đầu ra PWM mức logic không đảm bảo tương thích trực tiếp với nguồn/driver laser công suất. Không đấu laser công suất trực tiếp vào chân MCU; cần mạch driver, cách ly/bảo vệ thích hợp và quy trình an toàn quang học.

### 5.3 Cấu hình và trạng thái

| Lệnh | Chức năng |
|---|---|
| `$0` | In toàn bộ tham số hiện hành. |
| `$<id>=<value>` | Ghi tham số runtime (chỉ khi motor rảnh và hàng đợi rỗng). |
| `$RST` | Đưa tham số về mặc định trong firmware. |
| `$S` hoặc `?` | Trả trạng thái, lệnh đang chạy, tiến độ, vị trí, tần số và trạng thái laser. |

Các ID chính được ánh xạ trong `Process_Dollar_Command()`:

- `$1`, `$2`, `$3`: số bước/vòng X, số bước/vòng Y, mm/vòng; `$4` và `$5` là steps/mm tính ra và chỉ đọc.
- `$6`, `$7`: giới hạn tọa độ và số bước homing tối đa.
- `$10`–`$16`: tần số tối thiểu, tần số bắt đầu, G1, G0, homing, tần số tối đa và gia tốc.
- `$20`, `$21`: mức logic chiều dương X/Y.
- `$22`–`$25`: mức kích hoạt MIN_X, MAX_X, MIN_Y, MAX_Y.
- `$30`–`$32`: chế độ laser, duty và tần số laser.

Phản hồi UART có nhiều dạng: `OK`, thông báo `[RUN]`, trạng thái `[STATUS:...]`, thông báo lỗi `ERR:...`, cảnh báo endstop/homing và chuỗi hoàn thành `==> HE THONG DA THUC THI XONG TAT CA CAC LENH! <==`. Công cụ gửi TAP cần đợi đúng ACK của firmware đang nạp; không mặc định mọi dòng `OK` đều có nghĩa cả file đã chạy xong.

## 6. GUI gửi UART và file TAP

Thư mục chính: `Code/UART_Sender/GUI_UART_Sender/`.

### 6.1 Các module

| Tệp | Trách nhiệm |
|---|---|
| `main.py` | Điểm vào ứng dụng, tạo QApplication/MainWindow; có thể nhận đường dẫn file làm tham số. |
| `main_window.py` | Cửa sổ, thanh kết nối dùng chung, chọn cổng/baudrate/timeout và điều phối các tab. |
| `serial_manager.py` | Dò cổng serial, quản lý một kết nối dùng chung, đọc/ghi và transport mô phỏng `SIM`. |
| `config_tab.py` | Tab đọc/ghi tham số `$0`, `$<id>=...`, reset cấu hình và thao tác cấu hình firmware. |
| `tap_file_sender.py` | Làm sạch/preview file, gửi tuần tự, chờ phản hồi, pause/resume/stop và log. |
| `uart_terminal.py` | Terminal gửi/nhận ASCII/UTF-8 hoặc HEX, chọn line ending, xem và xuất log. |
| `app_settings.py` | Lưu và khôi phục tùy chọn ứng dụng. |
| `log_export.py` | Worker xuất log ra CSV/TXT. |
| `test_core.py` | Unit test phần logic, transport giả lập, settings và xuất log. |

GUI có dò cổng USB-UART phổ biến, kết nối serial chung giữa các tab, terminal trực tiếp, truyền TAP/G-code, xem trước lệnh, ACK/timeout có thể cấu hình, tạm dừng/tiếp tục, xuất log và chế độ giả lập nhận phản hồi thủ công. Chế độ `SIM` không tự sinh ACK sau khi gửi; người dùng nhập/phát phản hồi giả lập để kiểm tra đường đi nhận dữ liệu và timeout.

### 6.2 Cài đặt và chạy GUI

Yêu cầu ghi trong tài liệu của GUI là Python 3.9 trở lên. Mở terminal tại thư mục ứng dụng:

```bash
cd Code/UART_Sender/GUI_UART_Sender
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Có thể mở sẵn file bằng tham số:

```bash
python main.py "duong-dan/toi/file.tap"
```

Script CLI riêng có thể chạy như sau:

```bash
cd Code/UART_Sender
python test_UART.py "duong-dan/toi/file.tap"
```

`test_UART.py` là bản đơn giản hơn GUI: nó tìm cổng, chờ phản hồi có chứa `ok` hoặc báo lỗi/alarm. Khi dùng với firmware ở đây, hãy kiểm tra cách firmware phản hồi và timeout của script; bản CLI hiện dùng `readline()` lặp chờ và không có cơ chế timeout tổng cho từng lệnh nếu thiết bị im lặng.

### 6.3 Thiết lập ACK quan trọng

`uart_gui_settings.ini` có thể chứa cấu hình riêng theo máy đã lưu trước đó; trong bản hiện tại, giá trị ACK được lưu là:

```text
==> HE THONG DA THUC THI XONG TAT CA CAC LENH! <==
```

GUI cho phép sửa chuỗi ACK. Khi chạy với firmware khác hoặc khi firmware đổi thông báo, hãy chỉnh ACK/timeout trong GUI sao cho khớp phản hồi thực tế. File ini cũng lưu lựa chọn cổng, timeout, chế độ line ending, thư mục gần nhất và kích thước cửa sổ; đường dẫn thư mục đã lưu có thể là đường dẫn riêng của máy khác.

### 6.4 Chạy kiểm thử

Từ thư mục `Code/UART_Sender/GUI_UART_Sender/`:

```bash
python -m unittest -v test_core.py
# Hoặc nếu pytest đã cài:
python -m pytest -q
```

Dependencies được khai báo trong `requirements.txt` gồm PySide6, pyserial, pytest và PyInstaller. Bộ test là test ứng dụng desktop, không thay thế kiểm tra giao tiếp trên board thật.

## 7. Ghi chú, bản lưu theo buổi và tài liệu tham khảo

### 7.1 Nhật ký `Metting_Note/`

Có các thư mục buổi 1–9. Bảng dưới tóm lược nội dung để chọn đúng tài liệu; ngày là ngày ghi trong DOCX hoặc tên thư mục khi DOCX để trống/khác ngày:

| Buổi | Ngày ghi nhận | Nội dung chính theo ghi chú | Tệp nên mở |
|---|---|---|---|
| 1 | 10/09/2026 | Chọn hướng SLS, tìm bài báo, tìm hiểu board MKS DLC32, Rayforge/Aspire; có slide tổng quan hệ thống. | `Buoi1_20260910.docx`, `KLTN_Laze.pptx` |
| 2 | 18/09/2026 | Chuyển hướng sang STM32, tiếp tục viết tổng quan và khung khóa luận. | `Buoi2_20260918.docx`, `KLTN.docx` |
| 3 | 24/09/2026 | Học cách đọc bài báo, hoàn thiện tổng quan, tìm thư viện/giải pháp GRBL cho STM32. | `Buoi3_20260924.docx`, `KLTN.docx` |
| 4 | 01/10/2026 | Hướng dẫn đo nguồn/dòng, kiểm tra dây; ghi nhận máy hai trục chạy và đo thông số vít me. | `Buoi4_20261001.docx` |
| 5 | Theo thư mục 09/10/2026 | Hoàn thiện code và debug trên STM32; snapshot có project 3 trục và test PWM. Ngày trong biểu mẫu DOCX chưa điền. | `Buoi5_20261009.docx`, `Code/` bên trong thư mục buổi |
| 6 | 16/10/2026 | Học debug; thử source 3 trục gặp lỗi UART; định hướng viết bộ điều khiển hai trục mới. | `Buoi6_20261016.docx`, snapshot `2_axis` |
| 7 | 29/10/2026 | Điều chỉnh xung/tần số và profile chạy; chuyển giao tiếp sang tọa độ mm; dự kiến GUI, kiểm tra driver/endstop. | `Buoi7_20261029.docx`, snapshot firmware và `test_UART.py` |
| 8 | 04/11/2026 theo DOCX (thư mục ghi 06/11) | Bổ sung điều khiển laser hai chế độ, endstop và GUI UART. | `Buoi8_20261106.docx`, snapshot `GUI_UART_Sender` |
| 9 | 12/11/2026 | Ghi nhận hoàn thiện điều khiển mm/profile hình thang và GUI cấu hình laser; kế hoạch kiểm tra trục X. | `Buoi9_20261112.docx`, snapshot firmware/GUI |

Bảng trên là tóm tắt nhật ký, không phải chứng nhận tất cả tính năng đã được kiểm thử hoàn chỉnh. Buổi 2–3 có bản thảo khóa luận (`KLTN.docx`) về tổng quan in 3D/SLS và cơ sở lý thuyết; Buổi 1 có slide mô tả phần cứng XYZ, laser, camera và quy trình vận hành. Các buổi 5–9 lưu thêm source CubeIDE theo thời điểm; một số bản sao `GUI_UART_Sender` nằm trong Buổi 8 và Buổi 9. Dùng chúng để tra lịch sử, còn khi chỉnh sửa nên bắt đầu từ thư mục hiện tại `Code/`.

> Tên `Metting_Note` là tên thư mục như đang có trong repository. Một số ngày/tên buổi trong tài liệu có thể không hoàn toàn khớp nhau; xem chính nội dung DOCX nếu cần xác nhận mốc thời gian.

### 7.2 `Ref_docs/`

Thư mục chứa **58 PDF**. Tên tệp cho thấy bộ tham khảo tập trung vào selective laser sintering/melting, cơ chế liên kết và thiêu kết, laser-vật liệu, PA12/polymer, kim loại/gốm, thông số quá trình, mô phỏng và ứng dụng. Đây là thư viện nguồn tham khảo, không phải phần mềm và không được firmware/GUI đọc trực tiếp. Nên mở PDF để xác nhận tiêu đề, tác giả và nội dung trước khi trích dẫn; tên tệp có thể là tên tải xuống, chưa phải thông tin trích dẫn chuẩn.

## 8. Cài đặt, chạy thử và nạp firmware

### 8.1 Mở firmware bằng STM32CubeIDE

1. Cài STM32CubeIDE và firmware package STM32Cube FW_F1 tương thích với project (cấu hình `.ioc` ghi V1.8.7).
2. Import project CubeIDE tương ứng từ `Code/2_axis`, `Code/3-Axis_CTRL_CubeIDE_F103` hoặc `Code/Test_PWM`; không trộn các thư mục project với nhau.
3. Mở `.ioc` để kiểm tra MCU, pin, clock, timer và USART trước khi build.
4. Build trong IDE, kiểm tra cảnh báo/lỗi, sau đó nạp bằng ST-Link/SWD theo cấu hình board.
5. Dùng terminal serial/GUI để thử với nguồn và driver đã giới hạn dòng, tốc độ thấp và có khả năng ngắt nguồn nhanh.

Project đã chứa các thư mục `Debug/` và có thể có `.elf`/`.hex` cũ; không thể kết luận chúng khớp với source hiện tại chỉ vì chúng nằm trong repository. Build lại từ source trước khi nạp.

### 8.2 Kiểm tra lần đầu

- Thử mở serial đúng baudrate (đối chiếu `MX_USART1_UART_Init()`; GUI mặc định có thể khác cấu hình nếu người dùng đã đổi).
- Gửi `$0` để đọc cấu hình, rồi thử `$S` hoặc `?` để xem trạng thái.
- Kiểm tra cực tính endstop và chiều motor bằng thao tác thử an toàn; không chạy homing nếu chưa biết trạng thái active của công tắc.
- Thử gửi lệnh chuyển động ngắn, tốc độ thấp, không bật laser; xác nhận vị trí/chiều rồi mới kiểm tra từng tính năng khác.
- Kiểm tra ACK nhận được trên terminal trước khi dùng truyền file tự động.

## 9. Luồng đọc mã gợi ý

### Muốn hiểu firmware XY

1. Mở `Code/2_axis/2_axis.ioc` để biết phần cứng được cấu hình thế nào.
2. Đọc các `typedef`, `#define` và trạng thái toàn cục ở đầu `Core/Src/main.c`.
3. Đọc `Parse_And_Push_Command()` để hiểu cú pháp lệnh và modal state.
4. Đọc `Process_Dollar_Command()` để hiểu các tham số runtime.
5. Đọc `Start_Linear_Segment()` và `Setup_Velocity_Profile()` để xem quy đổi tọa độ/profile.
6. Đọc `main()` để xem luồng FIFO, homing, báo lỗi và phát lệnh.
7. Đọc `HAL_UART_RxCpltCallback()` và `HAL_TIM_PeriodElapsedCallback()` để hiểu phần interrupt.

### Muốn hiểu GUI

Bắt đầu từ `main.py` → `main_window.py`, sau đó theo một kết nối từ `serial_manager.py` đến `config_tab.py`, `tap_file_sender.py` hoặc `uart_terminal.py`. Cuối cùng đọc `test_core.py` để thấy các hành vi được kiểm thử bằng serial giả lập.

### Muốn theo dõi tiến trình đề tài

Đọc nhật ký buổi 1–9 theo thứ tự, xem slide và bản thảo khóa luận ở Buổi 1–3, sau đó đối chiếu các snapshot firmware trong Buổi 5–9 với phiên bản hiện tại trong `Code/`.

## 10. Việc cần xác minh trước khi dùng máy

1. **Cực tính chân và wiring:** pinout `.ioc` không thay thế sơ đồ đấu dây thực tế. Xác minh nguồn logic, common ground, pull-up, NO/NC và mức active của từng endstop.
2. **Thông số cơ khí:** xác nhận steps/rev, microstep, mm/rev, chiều dương và giới hạn hành trình. Giá trị phần mềm hiện có thể chưa đúng với máy.
3. **Giao thức của đúng firmware:** các project trong repository có parser, lệnh và phản hồi khác nhau. Đặc biệt prototype có trục Z và mã cung không đồng nghĩa firmware XY hỗ trợ cùng tập lệnh.
4. **Laser và an toàn:** chân MCU chỉ là tín hiệu điều khiển; xác nhận driver/cách ly, cực tính, nguồn, interlock, che chắn và bảo hộ laser theo thiết bị thật.
5. **ACK/timeout:** cấu hình ACK trong GUI phải khớp firmware; xác nhận hành vi dừng và trạng thái lỗi trước khi gửi file dài.
6. **Build reproducibility:** build lại trong CubeIDE và xác nhận đúng board/firmware trước khi nạp; không dựa vào binary trong `Debug/` mà chưa kiểm tra.

## 11. Thuật ngữ nhanh

| Thuật ngữ | Ý nghĩa trong repo này |
|---|---|
| **SLS** | Selective Laser Sintering — hướng công nghệ in 3D bằng laser thiêu kết vật liệu dạng bột, là nền tảng nghiên cứu trong các ghi chú/tài liệu. |
| **STM32F103C8T6** | Vi điều khiển dòng STM32F1 dùng trong các project firmware hiện có. |
| **CubeMX / `.ioc`** | Công cụ/tệp cấu hình pin, clock và peripheral cho STM32; `.ioc` không chứa toàn bộ logic điều khiển ứng dụng. |
| **UART / USART** | Giao tiếp nối tiếp giữa máy tính và board (thường qua USB-UART); ở `2_axis` cấu hình 115200 baud, 8N1. |
| **G-code** | Các dòng lệnh như `G0`, `G1`, `G28`, `X`, `Y`, `F`, `S`; tập lệnh hỗ trợ tùy firmware, không đồng nhất với toàn bộ chuẩn G-code CNC. |
| **TAP** | Tệp văn bản chứa chuỗi lệnh máy; GUI đọc, lọc chú thích rồi gửi các dòng qua UART. Phần mở rộng `.tap` tự nó không đảm bảo nội dung tương thích firmware. |
| **Stepper / STEP-DIR** | Động cơ bước nhận xung STEP để tiến bước và tín hiệu DIR để chọn chiều; board STM32 thường điều khiển thông qua driver động cơ riêng. |
| **Endstop / homing** | Công tắc giới hạn hành trình. Homing tìm công tắc mốc để thiết lập tọa độ gốc; sai logic NO/NC hoặc chiều tìm home có thể gây va chạm. |
| **FIFO / queue** | Hàng đợi vào trước-ra trước dùng để đệm các lệnh trước khi thực thi. Không nên gửi dồn quá sức chứa/nhịp xử lý của firmware. |
| **ISR / interrupt** | Hàm xử lý ngắt; trong firmware, UART dùng ngắt nhận byte và timer dùng ngắt định thời để tạo nhịp chuyển động. |
| **Bresenham** | Thuật toán phân phối số bước giữa X/Y để xấp xỉ đường thẳng bằng xung rời rạc đồng bộ. |
| **Profile tăng/giảm tốc** | Điều chỉnh tần số bước theo giai đoạn bắt đầu, chạy nhanh và giảm tốc để hạn chế khởi động/dừng đột ngột. |
| **PWM / PFM** | Tên các kiểu điều khiển laser được firmware/GUI đưa ra; Mode 1 dùng tần số với duty mặc định, Mode 2 cấu hình duty và tần số. Phải xác nhận ý nghĩa điện thực tế với driver laser. |
| **ACK** | Phản hồi mà GUI chờ để xác nhận lệnh hoặc nhóm lệnh. Cần chọn chuỗi phù hợp với phản hồi thật của firmware. |
| **Modal command** | Thiết lập còn hiệu lực cho các lệnh sau, ví dụ chế độ tọa độ `G90/G91`, loại chuyển động `G0/G1` và tần số `F`. |
| **Runtime config** | Tham số firmware đổi khi đang chạy qua UART; trong `2_axis`, một số tham số chỉ đổi khi motor rảnh, và hiện không được lưu vào bộ nhớ không mất điện. |
| **Snapshot** | Bản sao source lưu theo buổi họp để giữ lịch sử; không đồng nghĩa đó là project mới nhất hoặc bản đang dùng. |

---

README này được tổng hợp từ cấu trúc repository, source/config hiện có và các ghi chú dự án. Nếu cập nhật firmware, hãy cập nhật lại bảng pin, cú pháp lệnh, giá trị mặc định, ACK và hướng dẫn build để tài liệu luôn phản ánh đúng source mới nhất.
