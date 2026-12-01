# 💡 Dự án: Điều khiển LED 7 thanh với STM32F103C8T6 (`Bai3_Led7`)

Tài liệu này hướng dẫn chi tiết cách mô hình hóa, thiết kế phần cứng, tra cứu datasheet và lập trình điều khiển **LED 7 thanh (7-Segment Display)** sử dụng vi điều khiển **STM32F103C8T6** (Blue Pill) thông qua thư viện HAL.

---

## 📋 1. Thông số cấu hình hệ thống (Từ file `Bai3_Led7.ioc`)

Dựa trên cấu hình STM32CubeMX, hệ thống được thiết lập với các thông số phần cứng như sau:

* **Vi điều khiển:** `STM32F103C8T6` (Họ STM32F1, đóng gói LQFP48)
* **Nguồn xung nhịp (Clock):**
  * Thạch anh ngoài (HSE): `8 MHz` (chân `PD0-OSC_IN`, `PD1-OSC_OUT`)
  * Hệ thống PLL nhân 9 (`RCC_PLL_MUL9`) $\rightarrow$ **SYSCLK = 72 MHz**
  * APB1 Clock: `36 MHz` | APB2 Clock: `72 MHz`
* **Chuẩn nạp & Debug:** Serial Wire (`PA13`: SWDIO, `PA14`: SWCLK)
* **Trình biên dịch (Toolchain):** Keil MDK-ARM V5.32
* **Chân điều khiển (GPIO Output):** 7 chân từ `PA0` đến `PA6` (Port A) nối với 7 thanh LED (`a, b, c, d, e, f, g`).

---

## 🧱 2. Sơ đồ khối hệ thống (Block Diagram)

Dưới đây là sơ đồ khối mô tả luồng dữ liệu và kết nối phần cứng từ vi điều khiển ra LED 7 thanh:

```mermaid
flowchart LR
    subgraph MCU [STM32F103C8T6]
        direction TB
        CLK[HSE 8MHz -> PLL 72MHz] --> CORE[ARM Cortex-M3 Core]
        CORE --> GPIO[GPIO Port A: PA0 - PA6]
    end

    subgraph RES [Điện trở hạn dòng]
        R[7 x 220Ω - 330Ω]
    end

    subgraph LED [LED 7 Thanh]
        direction TB
        SEG[Thanh a, b, c, d, e, f, g]
        COM[Chân chung COM: VCC hoặc GND]
    end

    GPIO -->|PA0 -> a| R
    GPIO -->|PA1 -> b| R
    GPIO -->|PA2 -> c| R
    GPIO -->|PA3 -> d| R
    GPIO -->|PA4 -> e| R
    GPIO -->|PA5 -> f| R
    GPIO -->|PA6 -> g| R
    R --> SEG
```

---

## 📐 3. Mô hình hóa & Datasheet LED 7 thanh

### 3.1. Cấu tạo hình học của LED 7 thanh
Một LED 7 thanh cơ bản gồm 7 đoạn LED đơn được sắp xếp thành hình số `8` (ký hiệu từ **a** đến **g**):

```text
      a
    -----
   |     |
 f |     | b
   |  g  |
    -----
   |     |
 e |     | c
   |     |
    -----
      d
```

### 3.2. Phân loại theo Datasheet (Common Anode vs Common Cathode)
Để mô hình hóa chính xác trong code, ta cần xác định loại LED đang dùng:
1. **Common Cathode (CC - Anode riêng, Cathode chung):** Chân `COM` nối **GND**. Để thanh LED sáng, chân GPIO xuất mức **1 (HIGH / 3.3V)**.
2. **Common Anode (CA - Cathode riêng, Anode chung):** Chân `COM` nối **VCC (3.3V hoặc 5V)**. Để thanh LED sáng, chân GPIO xuất mức **0 (LOW / 0V)**.

### 3.3. Bảng ánh xạ chân (Pinout Mapping)
| Chân STM32 | Thanh LED | Bit trên `GPIOA->ODR` |
| :---: | :---: | :---: |
| `PA0` | **a** | Bit 0 (`0x01`) |
| `PA1` | **b** | Bit 1 (`0x02`) |
| `PA2` | **c** | Bit 2 (`0x04`) |
| `PA3` | **d** | Bit 3 (`0x08`) |
| `PA4` | **e** | Bit 4 (`0x10`) |
| `PA5` | **f** | Bit 5 (`0x20`) |
| `PA6` | **g** | Bit 6 (`0x40`) |

---

## 🔢 4. Bảng mã hóa hiển thị (Hex Encoding)

Quy ước thứ tự bit từ cao đến thấp là: `0 | g | f | e | d | c | b | a` (Bit 7 luôn bằng 0 vì không dùng dấu chấm `dp`).

| Số hiển thị | Thanh sáng | Mã nhị phân (CC) | Mã Hex (Common Cathode) | Mã Hex (Common Anode) |
| :---: | :--- | :---: | :---: | :---: |
| **0** | a, b, c, d, e, f | `0b0011 1111` | `0x3F` | `0xC0` |
| **1** | b, c | `0b0000 0110` | `0x06` | `0xF9` |
| **2** | a, b, d, e, g | `0b0101 1011` | `0x5B` | `0xA4` |
| **3** | a, b, c, d, g | `0b0100 1111` | `0x4F` | `0xB0` |
| **4** | b, c, f, g | `0b0110 0110` | `0x66` | `0x99` |
| **5** | a, c, d, f, g | `0b0110 1101` | `0x6D` | `0x92` |
| **6** | a, c, d, e, f, g | `0b0111 1101` | `0x7D` | `0x82` |
| **7** | a, b, c | `0b0000 0111` | `0x07` | `0xF8` |
| **8** | a, b, c, d, e, f, g | `0b0111 1111` | `0x7F` | `0x80` |
| **9** | a, b, c, d, f, g | `0b0110 1111` | `0x6F` | `0x90` |

---

## 💻 5. Code điều khiển mẫu (STM32 HAL)

Đoạn code dưới đây đặt trong file `Core/Src/main.c`. Ta sử dụng mảng tra cứu (Look-up Table) để ánh xạ số từ `0-9` sang tín hiệu điều khiển 7 chân `PA0` - `PA6`.

```c
/* USER CODE BEGIN PV */
// Bảng mã cho LED 7 thanh Common Cathode (Sáng ở mức 1)
// Nếu dùng Common Anode, hãy đảo bit (~) hoặc thay bằng mảng {0xC0, 0xF9, ...}
const uint8_t LED7_CODE[10] = {
    0x3F, // 0
    0x06, // 1
    0x5B, // 2
    0x4F, // 3
    0x66, // 4
    0x6D, // 5
    0x7D, // 6
    0x07, // 7
    0x7F, // 8
    0x6F  // 9
};
/* USER CODE END PV */

/* USER CODE BEGIN 0 */
// Hàm hiển thị 1 chữ số lên LED 7 thanh nối từ PA0 -> PA6
void LED7_Display(uint8_t num) {
    if (num > 9) return; // Bảo vệ tràn mảng
    
    uint8_t code = LED7_CODE[num];
    
    // Xuất từng bit ra các chân PA0 -> PA6
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, (code & 0x01) ? GPIO_PIN_SET : GPIO_PIN_RESET); // Thanh a
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, (code & 0x02) ? GPIO_PIN_SET : GPIO_PIN_RESET); // Thanh b
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_2, (code & 0x04) ? GPIO_PIN_SET : GPIO_PIN_RESET); // Thanh c
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_3, (code & 0x08) ? GPIO_PIN_SET : GPIO_PIN_RESET); // Thanh d
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, (code & 0x10) ? GPIO_PIN_SET : GPIO_PIN_RESET); // Thanh e
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, (code & 0x20) ? GPIO_PIN_SET : GPIO_PIN_RESET); // Thanh f
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_6, (code & 0x40) ? GPIO_PIN_SET : GPIO_PIN_RESET); // Thanh g
}
/* USER CODE END 0 */
```

### Vòng lặp chính (`main`)
```c
  /* USER CODE BEGIN WHILE */
  while (1)
  {
      // Đếm từ 0 đến 9, mỗi số hiển thị 1 giây
      for (uint8_t i = 0; i < 10; i++) {
          LED7_Display(i);
          HAL_Delay(1000);
      }
    /* USER CODE END WHILE */
  }
```

---

## ⚠️ 6. Lưu ý khi lắp mạch thực tế
1. **Điện trở hạn dòng:** Luôn mắc nối tiếp điện trở `220Ω - 330Ω` vào mỗi chân thanh LED (`a-g`) để tránh cháy LED và quá dòng chân GPIO của STM32 (dòng tối đa mỗi chân GPIO của STM32F103 là khoảng `25mA`).
2. **Kiểm tra loại LED:** Nếu nạp code vào mà LED hiển thị ngược (số 8 lại tắt hết, số 1 lại sáng 5 thanh), bạn đang dùng **Common Anode** $\rightarrow$ Chỉ cần đổi `GPIO_PIN_SET` và `GPIO_PIN_RESET` trong hàm `LED7_Display` hoặc dùng bảng mã Common Anode.
3.<img width="1200" height="896" alt="image" src="https://github.com/user-attachments/assets/5e7be0dc-4718-4c49-921f-05e08c7d9b76" />
