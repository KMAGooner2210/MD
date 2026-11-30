# Sổ tay công thức của đồ án (bản chuẩn hoá)

> Bản này **gộp và thay thế** hai nguồn: `cong_thuc_trong_do_an.md` (công thức theo nhóm) và mục "Công thức xuất hiện ở từng chặng" trong `voice_bai_01_luong_mot_luot_hoi.md`. Mọi số dòng code đã được dò lại trên mã nguồn hiện tại.
>
> Công thức viết bằng **chữ thường trong khung code** để đọc được ở mọi nơi (terminal, VS Code, GitHub), không phụ thuộc LaTeX.

---

## 0. Cách dùng sổ tay

### 0.1 Mỗi công thức trình bày theo đúng 7 mục

| Mục | Trả lời câu hỏi |
|---|---|
| **Bản chất** | Phép tính này để làm gì, ý tưởng cốt lõi trong 1–2 câu |
| **Công thức** | Viết đúng dạng code đang chạy |
| **Thành phần** | Từng ký hiệu nghĩa là gì, đơn vị, giá trị trong dự án |
| **Thay số** | Tính từng bước, ưu tiên số thật của câu 1 và câu 2 |
| **Code** | File, dòng, đoạn trích ngắn |
| **Chuẩn giáo trình** | Tên chuẩn, nguồn trích dẫn được, đồ án chọn gì khác |
| **Hỏi – đáp** | Câu hội đồng dễ hỏi và câu trả lời mẫu |

### 0.2 Quy ước

- `VT/` = `Voice_Test/voice_assistant_edge_ai/`; `SK/` = `Smart_Kiosk_Backup/`.
- ★ bắt buộc nắm (có trong báo cáo hoặc rất dễ bị hỏi); ☆ nên hiểu nguyên lý.
- `x[n]` mẫu vào thứ n, `y[n]` mẫu ra thứ n, `x[n−1]` mẫu vào ngay trước.
- Đoạn code trích được **rút gọn** (gộp dòng, bỏ kiểm tra phụ) nhưng giữ nguyên phép tính; số dòng là số dòng thật.
- `fs` tần số lấy mẫu = 16 000 Hz. Một mẫu PCM16 = 2 byte.
- `⌈a⌉` làm tròn lên, `⌊a⌋` làm tròn xuống, `clamp(v, a, b)` kẹp v vào đoạn [a, b], `>>` dịch phải bit.

### 0.3 Hai câu hỏi thật dùng để thay số (log gateway ngày 29/11/2026)

| | Câu 1 | Câu 2 |
|---|---|---|
| Nội dung | "Công thức bánh mì đặc biệt" | "Các món ăn đồ uống hot nhất hiện nay" |
| Thời điểm, mã | 18:17, `voice-1-121680` | 18:20, `voice-2-306891` |
| Thời lượng / byte | 2,368 s / 75 776 B | 4,224 s / 135 168 B |
| Khung xử lý / khung gửi | 148 / 74 | 264 / 132 |
| Whisper bỏ im lặng | 0,464 s | 1,280 s |
| Whisper: thời gian / độ tin cậy | 1,228 s / 0,874 | 1,281 s / 0,526 (nghe thành "mồn", "hót") |
| Điểm khớp lệnh cao nhất | 0,359 ("tăng âm thanh") | 0,40 ("đồng ý chọn món này") |
| Chọn công cụ | luật, 0,013 s | Ollama, 2,095 s |
| Chạy công cụ | `get_product_recipe_by_name`, 0,512 s (hỏi Pi) | `get_food_trends`, 0,16 s (SQLite laptop) |
| Piper + gửi kết quả | 0,974 s | 1,062 s |
| Tổng phía gateway | ≈ 2,73 s | ≈ 4,60 s |

### 0.4 Bản đồ: chặng nào dùng công thức nào

| Chặng | Việc | Công thức |
|---|---|---|
| 0 | Board khởi động, bật micro, tìm gateway | CT-01, CT-02, CT-39, CT-42 |
| 1 | Bấm nút, tạo mã, bắt đầu đếm hạn chờ | CT-03, CT-04 |
| 2 | Ghi âm: xử lý từng khung 16 ms | CT-05 → CT-19 |
| 3 | Gửi lên gateway | CT-20 |
| 4 | Gateway đối chiếu, xác thực | CT-21, CT-40 |
| 5 | Whisper | CT-22, CT-23 |
| 6 | Lệnh thiết bị? | CT-24 |
| 7 | Luật hoặc Ollama | (không có công thức, chỉ đo thời gian) |
| 8 | Chạy công cụ | CT-25 (câu 1); CT-33 → CT-38 (câu 2) |
| 9 | Dựng câu trả lời | (mẫu cố định, không có công thức) |
| 10 | Piper, kho âm thanh | CT-26 → CT-29 |
| 11 | Board tải file | CT-30 |
| 12 | Phát loa | CT-31 (và lại CT-15) |
| Tổng | Độ trễ | CT-32 |
| Ngoài lượt hỏi | MQTT (ký, chống phát lại), kiosk, bếp | CT-39, CT-41, CT-43 → CT-48 |

---

# PHẦN A. MỘT LƯỢT HỎI, THEO TỪNG CHẶNG

## Chặng 0 – Board khởi động và bật micro

### CT-01 ★ Tần số lấy mẫu và định lý Nyquist

**Bản chất.** Muốn ghi lại được một âm có tần số f thì mỗi chu kỳ của nó phải được "chụp" ít nhất 2 lần. Chụp thưa hơn thì âm cao bị gập xuống thành một âm thấp giả (aliasing) và không gỡ ra được nữa.

**Công thức**
```text
fs ≥ 2 × f_max          f_Nyquist = fs / 2
```

**Thành phần**

| Ký hiệu | Nghĩa | Trong dự án |
|---|---|---|
| fs | số mẫu mỗi giây | 16 000 Hz |
| f_max | tần số cao nhất muốn giữ | ≤ 8 000 Hz |
| f_Nyquist | giới hạn trên giữ được | 8 000 Hz |

**Thay số**
```text
f_Nyquist = 16 000 / 2 = 8 000 Hz
```
Năng lượng chính của tiếng nói nằm dưới khoảng 4 kHz; phụ âm xát "s", "x" lên tới 6–8 kHz. 16 kHz giữ đủ cả hai, và cũng là tần số đầu vào Whisper yêu cầu. Gateway cũng phải hạ âm Piper về 16 kHz (CT-27) vì lý do này.

**Code** – `VT/src/config/audio_config.h:25`
```cpp
constexpr uint32_t SAMPLE_RATE_HZ = 16000;
```

**Chuẩn giáo trình.** Định lý lấy mẫu Nyquist–Shannon. Nguồn: A. V. Oppenheim, R. W. Schafer, *Discrete-Time Signal Processing*, 3rd ed., Pearson, 2010 (chương lấy mẫu tín hiệu liên tục).

**Hỏi – đáp.**
- *Sao không lấy 44,1 kHz cho hay?* — Tiếng nói không cần trên 8 kHz; 44,1 kHz tốn gấp 2,76 lần bộ nhớ và băng thông mà Whisper vẫn phải hạ về 16 kHz.

---

### CT-02 ★ Tần số xung nhịp I²S – công thức (2.1), (2.2) trong báo cáo

**Bản chất.** I²S truyền mẫu từng bit. Mỗi lần lấy mẫu có 2 khe (trái, phải), mỗi khe 32 nhịp, nên mỗi giây phải có 64 × fs nhịp bit.

**Công thức**
```text
f_SCK = fs × N_khe × N_bit/khe = 64 × fs            (2.1)
f_WS  = fs
```

**Thành phần**

| Ký hiệu | Nghĩa | Trong dự án |
|---|---|---|
| f_SCK | tần số xung nhịp bit (BCLK) | 1,024 MHz |
| N_khe | số khe mỗi lần lấy mẫu | 2 (CH0, CH1) |
| N_bit/khe | số nhịp mỗi khe | 32 |
| f_WS | tần số tín hiệu chọn kênh (LRCLK) | 16 kHz |

**Thay số**
```text
f_SCK = 64 × 16 000 = 1 024 000 Hz = 1,024 MHz      (2.2)
```
Phép tính phụ – bộ đệm DMA:
```text
8 bộ đệm × 256 khung = 2 048 khung → 2 048 / 16 000 = 0,128 s = 128 ms
```
Nghĩa là nếu vòng `loop()` bị chậm dưới 128 ms thì micro chưa mất mẫu nào.

**Code** – `VT/src/drivers/mic_driver.cpp:195–215`, `VT/src/config/audio_config.h:67–103`
```cpp
config.sample_rate     = AudioConfig::SAMPLE_RATE_HZ;   // 16000 → WS = 16 kHz
config.bits_per_sample = I2S_BITS_PER_SAMPLE_32BIT;     // 32 nhịp mỗi khe
config.channel_format  = I2S_CHANNEL_FMT_RIGHT_LEFT;    // 2 khe
config.dma_buf_count   = 8;  config.dma_buf_len = 256;
```

**Chuẩn giáo trình.** Philips Semiconductors, *I²S bus specification* (1986), nay là NXP UM11732. Datasheet INMP441 (InvenSense/TDK) quy định khung 64 nhịp SCK cho mỗi chu kỳ WS, dữ liệu 24 bit, bit cao gửi trước.

**Hỏi – đáp.**
- *Micro chỉ 1 kênh, sao lại 2 khe?* — Chuẩn I²S luôn có khe trái và phải. Chân L/R của INMP441 nối GND nên nó chỉ nói ở khe CH0; khe còn lại bỏ đi.

---

## Chặng 1 – Bấm nút: tạo mã câu hỏi, bắt đầu đếm hạn chờ

### CT-03 ☆ Mã câu hỏi (request_id)

**Bản chất.** Mỗi câu hỏi cần một mã duy nhất để gateway ghép đúng âm thanh với kết quả và file trả lời.

**Công thức**
```text
request_id = "voice-" + số_thứ_tự + "-" + millis()
```

**Thay số**
```text
voice-1-121680 :  câu thứ 1,  121 680 ms = 121,68 s ≈ 2 phút sau khi bật board
voice-2-306891 :  câu thứ 2,  306 891 ms = 306,9 s ≈ 5 phút 7 giây
```
Kiểm tra chéo: board khởi động 18:14:51 → + 306,9 s = 18:19:58, khớp câu 2 ghi lúc 18:20.

**Code** – `VT/src/voice/voice_manager.cpp:3105`
```cpp
snprintf(..., "voice-%lu-%lu", sequence, millis());
```

**Hỏi – đáp.** *Sao không dùng UUID?* — Board không cần mã ngẫu nhiên toàn cầu; số thứ tự + thời điểm đã đủ duy nhất trong một phiên, ngắn và đọc log được ngay.

---

### CT-04 ★ Hạn chờ an toàn khi `millis()` tràn số

**Bản chất.** `millis()` là số 32 bit không dấu, sau khoảng 49,7 ngày quay về 0. Phép trừ không dấu là phép trừ modulo 2³², nên **hiệu** hai mốc thời gian vẫn đúng kể cả khi tràn.

**Công thức**
```text
Đúng:  (now − start) ≥ T          (tính modulo 2^32)
Sai:   now ≥ start + T
Chu kỳ tràn = 2^32 ms = 4 294 967 296 ms ≈ 49,7 ngày
```

**Thành phần**

| Ký hiệu | Nghĩa | Trong dự án |
|---|---|---|
| now | `millis()` hiện tại | – |
| start | lúc vào trạng thái | – |
| T | hạn chờ của trạng thái | READY, LISTENING 5 s; RECORDING 25 s; FINALIZE 2 s; CONNECTING 15 s; UPLOAD 30 s; PROCESSING 60 s; PLAYBACK 30 s; RECOVERY 10 s |

**Thay số** (giả sử start ngay trước lúc tràn)
```text
start = 4 294 900 000,  sau khi tràn now = 30 000
now − start (không dấu) = (2^32 − 4 294 900 000) + 30 000 = 67 296 + 30 000 = 97 296 ms
97 296 ≥ 90 000  → đúng là đã quá 90 s
Cách sai: start + T = 4 294 990 000 → vượt 2^32 nên tràn thành 22 704.
          Ngay sau khi vào trạng thái, now = 4 294 950 000 (mới 50 s, chưa quá hạn):
          now ≥ 22 704 → báo "quá hạn" ngay lập tức  ✘
          Cách đúng: now − start = 50 000 < 90 000 → chưa quá hạn  ✔
```

**Code** – `VT/src/voice/voice_state.h:436–510` (bảng hạn chờ), `VT/voice_assistant_edge_ai.ino:2005`
```cpp
} else if (currentTimeMs - gatewayLostSinceMs >= NetworkConfig::GATEWAY_LOST_RESTART_MS) {
```

**Chuẩn giáo trình.** Số học modulo trên số nguyên không dấu (chuẩn C/C++ quy định phép trừ `unsigned` quay vòng modulo 2ⁿ). Đây là cách viết chuẩn trong lập trình nhúng Arduino.

**Hỏi – đáp.** *Board chạy quá 49,7 ngày có lỗi không?* — Không, vì mọi phép so thời gian đều viết dạng hiệu.

---

## Chặng 2 – Ghi âm: chuỗi phép tính trên mỗi khung 16 ms

Thứ tự thật trong code (`VT/src/audio/audio_filters.cpp:2148–2252` và `audio_frontend.cpp`):

```text
khe I²S 32 bit → [CT-06] 24 bit → [CT-07] khử DC → [CT-08] lọc 80 Hz → [CT-09] 16 bit
   → [CT-14] AGC → [CT-15] giới hạn mềm → đo [CT-10] RMS, [CT-11] dBFS, [CT-12] SNR, [CT-13] cắt đỉnh
   → [CT-16] nền nhiễu → [CT-17] ngưỡng nói → [CT-18] quyết định bắt đầu/kết thúc → ghi PSRAM → [CT-19] dung lượng
```

### CT-05 ★ Khung xử lý: đổi giữa số mẫu và thời gian

**Bản chất.** Board không xử lý từng mẫu lẻ mà gom 256 mẫu thành một khung. Mọi phép đo (RMS, AGC, nền nhiễu, VAD) cập nhật **một lần mỗi khung**, nên "số khung" là đơn vị thời gian của bộ phát hiện tiếng nói.

**Công thức**
```text
T_khung = N_mẫu / fs              số khung mỗi giây = fs / N_mẫu
thời gian = số khung × T_khung
```

**Thay số**
```text
T_khung = 256 / 16 000 = 0,016 s = 16 ms          16 000 / 256 = 62,5 khung/s (code lấy nguyên 62)
Câu 1: 2,368 / 0,016 = 148 khung                 Câu 2: 4,224 / 0,016 = 264 khung
Bắt đầu nói 3 khung = 48 ms; kết thúc 8 khung = 128 ms; hiệu chuẩn nhiễu 50 khung = 800 ms
```

**Code** – `VT/src/config/audio_config.h:91, 134–157`
```cpp
constexpr float FRAME_DURATION_MS = (I2S_FRAME_COUNT * 1000.0f) / SAMPLE_RATE_HZ;   // 16,0
```

**Chỗ dễ nhầm – ba loại "khung"**

| Loại | Kích thước | Thời lượng | Dùng cho |
|---|---|---|---|
| Khung xử lý | 256 mẫu = 512 B | 16 ms | lọc, RMS, VAD |
| Khung gửi WebSocket | 1 024 B = 512 mẫu | 32 ms | tải âm thanh lên (CT-20) |
| `STREAM_FRAME_DURATION_MS = 20` | 320 mẫu = 640 B | 20 ms | chỉ là hằng số khai báo trong `network_config.h:338`, **không** được dùng để gửi |

**Hỏi – đáp.** *Sao 256 mà không 320 (20 ms)?* — 256 là lũy thừa của 2, khớp kích thước bộ đệm DMA; 16 ms vẫn đủ ngắn để VAD phản ứng nhanh.

---

### CT-06 ★ Đổi mẫu 32 bit → 24 bit (dịch phải số học)

**Bản chất.** INMP441 gửi mẫu 24 bit có dấu, bit cao trước, vào khe 32 bit. 24 bit dữ liệu vì thế nằm ở bit 31…8, còn 8 bit thấp là thừa. Giá trị đọc được bằng **mẫu thật × 256**. Dịch phải 8 bit vừa bỏ 8 bit thừa vừa chia 256, và vì biến là `int32_t` nên dấu được giữ.

**Công thức**
```text
x24 = x32 >> 8                 (tương đương ⌊x32 / 256⌋)
```

**Thành phần**

| Ký hiệu | Nghĩa |
|---|---|
| x32 | số `int32_t` đọc từ khe I²S |
| x24 | mẫu 24 bit thật, khoảng −8 388 608 … +8 388 607 |
| `>> 8` | dịch phải 8 bit, chép bit dấu vào các bit trống phía trên (dịch số học) |

**Thay số**
```text
Mẫu dương 1 000 : khe = 0x0003E800 (256 000)  >> 8 = 0x000003E8 = 1 000   ✔
Mẫu âm −5      : khe = 0xFFFFFB00 (−1 280)    >> 8 = 0xFFFFFFFB = −5      ✔
Nếu lỡ dùng uint32_t: 0xFFFFFB00 >> 8 = 0x00FFFFFB = 16 777 211          ✘ (thành tiếng "bụp")
```

**Code** – `VT/src/audio/audio_frontend.cpp:906`
```cpp
int32_t AudioFrontend::convertRawWordToPcm24(int32_t rawWord) const {
    // ESP32-S3 dùng signed int32_t. Phép dịch phải trên target giữ bit dấu.
    return rawWord >> RAW_I2S_TO_PCM24_SHIFT;   // 8
}
```

**Chuẩn giáo trình.** Biểu diễn bù hai (two's complement) và dịch phải số học. Từ C++20, chuẩn ngôn ngữ quy định `>>` trên số âm là dịch số học; trước đó là "do trình biên dịch quyết định", và GCC cho ESP32 luôn dịch số học. Định dạng khe lấy từ datasheet INMP441.

**Hỏi – đáp.** *Sao không giữ luôn 32 bit?* — 8 bit thấp không có thông tin; đưa về đúng thang 24 bit thì các bộ lọc tính trên đúng giá trị mẫu.

---

### CT-07 ★ Khử thành phần một chiều (DC blocker)

**Bản chất.** Tín hiệu micro thường bị cộng một độ lệch gần như không đổi (DC). Phép trừ hai mẫu liên tiếp xoá phần không đổi; hồi tiếp 0,995·y[n−1] bù lại phần dao động. Kết quả: chỉ vùng sát 0 Hz bị bỏ, tiếng nói đi qua gần như nguyên vẹn, và tín hiệu dao động đúng quanh 0.

**Công thức**
```text
y[n] = x[n] − x[n−1] + R × y[n−1]          R = 0,995
H(z) = (1 − z⁻¹) / (1 − R·z⁻¹)
f_c ≈ (1 − R) × fs / (2π)
```

**Thành phần**

| Ký hiệu | Nghĩa | Trong dự án |
|---|---|---|
| x[n], x[n−1] | mẫu vào hiện tại, mẫu vào trước | thang 24 bit |
| y[n], y[n−1] | mẫu ra hiện tại, mẫu ra trước | – |
| R | hệ số hồi tiếp (điểm cực) | 0,995 |
| giá trị đầu | x[−1], y[−1] | 0 (đặt trong `begin()`, `reset()`) |

**Thay số**

Tần số cắt:
```text
f_c ≈ (1 − 0,995) × 16 000 / (2π) = 80 / 6,283 ≈ 12,7 Hz
```
Thử với đầu vào chỉ có độ lệch D = 1 000 (số ví dụ, không phải tham số):
```text
n=0: y = 1000 − 0    + 0,995 × 0    = 1000      (chưa có mẫu trước nên chưa trừ được)
n=1: y = 1000 − 1000 + 0,995 × 1000 = 995       (từ đây phép trừ luôn = 0)
n=2: y = 0 + 0,995 × 995            = 990
n  : y = D × 0,995^n   → 200 mẫu (12,5 ms) ≈ 367;  1 000 mẫu (62,5 ms) ≈ 6,7
Code cắt phần lẻ mỗi bước nên về đúng 0 sớm hơn: ở thang 16 bit, D = 1000 về 0 sau 456 mẫu ≈ 28,5 ms.
```
Độ lợi theo tần số:
```text
0 Hz → 0      12,7 Hz → 0,707 (−3 dB)      80 Hz → 0,990      1 000 Hz → 1,002
```

**Code** – `VT/src/config/audio_config.h:186`, `VT/src/audio/audio_filters.cpp:210–247`
```cpp
const long double outputSample = inputSample - previousInputSample_
                               + coefficient_ * previousOutputSample_;   // x[n] − x[n−1] + 0,995·y[n−1]
previousInputSample_  = inputSample;
previousOutputSample_ = clampToInt32(outputSample);
```

**Chuẩn giáo trình.** "DC blocker" – bộ lọc thông cao IIR bậc 1 với một điểm không tại z = 1 và một điểm cực tại z = R. Nguồn: J. O. Smith III, *Introduction to Digital Filters with Audio Applications*, CCRMA – Stanford (mục "DC Blocker"); R. G. Lyons, *Understanding Digital Signal Processing*, 3rd ed., Prentice Hall, 2010. Đồ án chỉ tự chọn R = 0,995.

**Hỏi – đáp.**
- *Số 1 000 ở đâu ra?* — Là đầu vào thử, chọn cho dễ nhân. Bộ lọc tuyến tính nên thay số nào cũng ra D × 0,995ⁿ.
- *y[n] tính đến bao giờ?* — Không dừng; mỗi mẫu mới tính một lần, 16 000 lần mỗi giây.
- *R = 0,95 được không?* — f_c sẽ lên khoảng 130 Hz, cắt vào giọng trầm. R càng gần 1 càng chỉ cắt sát 0 Hz nhưng độ lệch tan chậm hơn.

---

### CT-08 ★ Lọc thông cao RC bậc 1, cắt 80 Hz

**Bản chất.** Cùng nguyên lý với CT-07 (trừ hai mẫu để bỏ phần đứng yên, hồi tiếp để giữ phần dao động), nhưng hệ số xa 1 hơn nên cắt cao hơn: bỏ tiếng ù quạt, máy hút mùi, rung bàn, gió, điện lưới 50 Hz – những âm không giúp nhận dạng chữ mà làm RMS tăng giả.

**Công thức**
```text
RC = 1 / (2π × f_c)        Δt = 1 / fs        α = RC / (RC + Δt)
y[n] = α × ( y[n−1] + x[n] − x[n−1] )
```

**Rút ra từ mạch RC (để hiểu tận gốc)**
```text
Mạch RC thông cao:        v_out = RC × d(v_in − v_out)/dt
Thay đạo hàm bằng hiệu:   y[n] = (RC/Δt) × [ (x[n] − x[n−1]) − (y[n] − y[n−1]) ]
Chuyển y[n] sang trái:    y[n] × (1 + RC/Δt) = (RC/Δt) × ( y[n−1] + x[n] − x[n−1] )
Chia hai vế:              y[n] = RC/(RC+Δt) × ( y[n−1] + x[n] − x[n−1] )  = α × (...)
```

**Thành phần**

| Ký hiệu | Nghĩa | Trong dự án |
|---|---|---|
| f_c | tần số cắt | 80 Hz |
| RC | hằng số thời gian của mạch | 1,989 ms |
| Δt | khoảng cách hai mẫu | 62,5 µs |
| α | hệ số lọc, tính một lần lúc khởi động | 0,9695 |
| `x[n] − x[n−1]` | mẫu đã **thay đổi** bao nhiêu – phần đứng yên cho 0 | – |
| `y[n−1]` | nhớ hình dạng sóng đã đi qua | – |
| `× α` (< 1) | mỗi bước "rò" một chút, thứ gì quá chậm sẽ tắt dần | – |

**Thay số**
```text
RC = 1 / (2π × 80) = 0,0019894 s
Δt = 1 / 16 000    = 0,0000625 s
α  = 0,0019894 / (0,0019894 + 0,0000625) = 0,0019894 / 0,0020519 ≈ 0,9695
```
Độ lợi theo tần số:
```text
0 Hz → 0      20 Hz → 0,24 (−12,3 dB)     50 Hz → 0,53 (−5,6 dB)     80 Hz → 0,70 (−3,1 dB)
150 Hz → 0,87       300 Hz → 0,95          1 000 Hz → 0,98            4 000 Hz → 0,98
```
Thử đầu vào không đổi 1 000:
```text
n=0: 0,9695 × (0 + 1000 − 0)       = 969,5
n=1: 0,9695 × (969,5 + 1000 − 1000) = 940,0
sau 23 mẫu (1,4 ms) còn một nửa; sau 200 mẫu chỉ còn ≈ 2 (DC blocker lúc đó còn 367)
```

**Code** – `VT/src/config/audio_config.h:199`, `VT/src/audio/audio_filters.cpp:553–631`
```cpp
const float rcSeconds = 1.0f / (TWO_PI_VALUE * cutoffFrequencyHz_);   // RC
alpha_ = rcSeconds / (rcSeconds + sampleIntervalSeconds);             // α
const long double outputSample = alpha_ * (previousOutputSample_ + inputSample - previousInputSample_);
```

**Chuẩn giáo trình.** Bộ lọc RC thông cao bậc 1 rời rạc hoá; hai công thức `α = RC/(RC+Δt)` và `y[n] = α(y[n−1] + x[n] − x[n−1])` là dạng chuẩn (xem mục "High-pass filter – Discrete-time realization" trên Wikipedia, và các giáo trình mạch – DSP nhập môn). Bậc 1 nên giảm dần 6 dB mỗi lần giảm nửa tần số, không cắt phắt.

**Hỏi – đáp.**
- *Đã có lọc 80 Hz sao còn khử DC?* — Hai khâu nhắm hai thứ khác nhau: khử DC (12,7 Hz) chỉ lo độ lệch, gần như không chạm tín hiệu; lọc 80 Hz lo tiếng ù 12–80 Hz. Tách ra để bật/tắt và thống kê riêng.
- *Sao 80 Hz?* — Giọng nam trầm bắt đầu khoảng 85 Hz; vùng quyết định độ rõ chữ là 300–3 400 Hz. 80 Hz bỏ được phần lớn tiếng ù mà gần như không chạm giọng.

---

### CT-09 ★ Đổi 24 bit → 16 bit (sau khi lọc)

**Bản chất.** Lọc ở 24 bit để phép tính giữ nhiều chữ số có nghĩa; xong mới hạ về 16 bit (định dạng Whisper và WebSocket dùng). Kẹp để không tràn.

**Công thức**
```text
x16 = clamp( x24 >> 8,  −32 768,  32 767 )        tổng hợp: x16 ≈ x32 / 65 536
```

**Thay số**
```text
khe 0x12345600 → >>8 → 0x123456 (1 193 046) → >>8 → 0x1234 (4 660)
Dải động lý thuyết ≈ 6,02 × số bit:  24 bit ≈ 144 dB,  16 bit ≈ 96 dB — vẫn dư cho tiếng nói
```

**Code** – `VT/src/audio/audio_filters.cpp:2054`
```cpp
int32_t converted = sample >> AudioConfig::PCM24_TO_PCM16_SHIFT;          // 8
if (converted > PCM16_MAXIMUM_VALUE) converted = PCM16_MAXIMUM_VALUE;     // kẹp
```

**Chỗ dễ nhầm.** Báo cáo chương 2 đang viết "chuyển về 16 bit rồi lọc" – code làm **ngược lại**: lọc ở 24 bit rồi mới chuyển.

---

### CT-10 ★ RMS – độ to của một khung

**Bản chất.** Một con số đại diện cho "độ to" của 256 mẫu dao động âm–dương. Bình phương để mẫu âm không triệt mẫu dương, lấy trung bình, rồi khai căn để về lại đơn vị mẫu. Code trừ trung bình trước để phần lệch DC còn sót không làm RMS tăng giả.

**Công thức**
```text
x̄   = (1/N) × Σ x[n]
RMS = √( (1/N) × Σ (x[n] − x̄)² )          N = 256
```

**Thay số**
```text
[1000, −1000, 1000, −1000]: x̄ = 0;  bình phương TB = 1 000 000;  RMS = 1 000
[1500,  −500, 1500,  −500]: x̄ = 500; sau khi trừ vẫn là ±1000;   RMS = 1 000  (độ lệch không ảnh hưởng)
Sóng sin biên độ A: RMS = A / √2 ≈ 0,707 × A
```

**Code** – `VT/src/audio/audio_filters.cpp:936–1005` (cùng cách tính ở `audio_quality.cpp:275–308`)
```cpp
const long double mean = sum / sampleCount;
squareSum += (samples[i] - mean) * (samples[i] - mean);
return sqrt(squareSum / sampleCount);
```

**Chuẩn giáo trình.** Giá trị hiệu dụng (root mean square). Khi trừ trung bình, đây chính là **độ lệch chuẩn** của khung. Dùng làm "năng lượng ngắn hạn" trong nhận dạng tiếng nói: L. R. Rabiner, R. W. Schafer, *Theory and Applications of Digital Speech Processing*, Pearson, 2011.

---

### CT-11 ★ dBFS – decibel so với mức tối đa

**Bản chất.** Đổi RMS sang thang logarit giống cách tai nghe. 0 dBFS là mức to nhất số 16 bit biểu diễn được; càng âm càng nhỏ.

**Công thức**
```text
dBFS = 20 × log10( RMS / 32 767 )          kẹp trong [−120, 0]
```
Hệ số 20 (không phải 10) vì RMS là tỉ lệ **biên độ**; công suất tỉ lệ với bình phương biên độ, 10·log(A²) = 20·log(A).

**Thay số (các ngưỡng thật của dự án)**
```text
RMS 6 000 (mục tiêu AGC)        → 20·log10(6000/32767) = −14,7 dBFS
RMS 1 800 (tiếng nói mạnh)      → −25,2 dBFS
RMS   700 (ngưỡng nói tối thiểu) → −33,4 dBFS
RMS   250 (cổng AGC)            → −42,3 dBFS
RMS   100 (nền nhiễu nhỏ nhất)  → −50,3 dBFS
```

**Code** – `VT/src/audio/audio_quality.cpp:860–902`
```cpp
metrics.dbfs = 20.0f * log10f(metrics.rms / fullScale);
```

**Chuẩn giáo trình.** Chuẩn AES17 định nghĩa 0 dBFS là RMS của **sóng sin** đạt đỉnh tối đa. Code lấy mốc là **giá trị đỉnh** 32 767, nên một sóng sin cực đại theo code đọc ra 20·log10(0,707) = **−3 dBFS**. Đây là khác biệt quy ước, không phải lỗi – nếu bị hỏi thì nói rõ.

---

### CT-12 ☆ Tỉ số tín hiệu trên nhiễu (SNR)

**Bản chất.** Tiếng nói to gấp mấy lần nền nhiễu.

**Công thức**
```text
SNR    = RMS_tín_hiệu / RMS_nền_nhiễu            (code lưu dạng tỉ lệ)
SNR_dB = 20 × log10(SNR)
```

**Thay số**
```text
RMS 3 000, nền 500 → SNR = 6 → 20·log10(6) ≈ 15,6 dB
```

**Code** – `VT/src/audio/audio_quality.cpp:1248–1266`
```cpp
return signalRms / noiseFloorRms;
```

---

### CT-13 ☆ Tỉ lệ cắt đỉnh (clipping)

**Bản chất.** Mẫu chạm sát giới hạn 16 bit nghĩa là sóng bị "cụt đầu", méo. Khung như vậy không được dùng để học nền nhiễu, và VAD không bắt đầu nói từ khung méo nặng.

**Công thức**
```text
r_clip = (số mẫu có |x| ≥ 32 000) / N          gắn cờ khi số mẫu ≥ 3
```

**Thay số**
```text
5 mẫu trong 256 → r = 5/256 ≈ 1,95 %, có cờ cắt đỉnh
```

**Code** – `VT/src/audio/audio_quality.cpp:279–319`
```cpp
if (rawMagnitude >= AudioConfig::PCM16_CLIPPING_THRESHOLD) metrics.clippingSampleCount++;   // 32 000
```

---

### CT-14 ★ Tự động điều chỉnh độ lợi (AGC)

**Bản chất.** Người nói nhỏ hay to, đứng gần hay xa, AGC đều kéo độ to về khoảng 6 000 để Whisper nghe đều. Nó không nhảy thẳng mà tiến dần: **giảm nhanh** (tránh vỡ tiếng khi có tiếng to đột ngột), **tăng chậm** (không khuếch đại nhầm tiếng ồn ngắn). Khung quá nhỏ thì không khuếch đại.

**Công thức**
```text
Nếu RMS ≤ 250:  G_đích = 1
Ngược lại:      G_đích = clamp( 6 000 / RMS,  0,5,  4,0 )

G ← G + (G_đích − G) × k          k = 0,25 nếu G_đích < G  (giảm, "attack")
                                  k = 0,02 nếu G_đích ≥ G  (tăng, "release")
y[n] = clamp( round(x[n] × G),  −32 768,  32 767 )

Số khung để đi được 63 % quãng đường ≈ −1 / ln(1 − k)
```

**Thành phần**

| Ký hiệu | Nghĩa | Trong dự án |
|---|---|---|
| RMS | độ to khung hiện tại | – |
| 6 000 | độ to mục tiêu (≈ −14,7 dBFS) | `AGC_TARGET_RMS` |
| 0,5 … 4,0 | độ lợi nhỏ nhất, lớn nhất | – |
| 250 | cổng nhiễu: dưới mức này không khuếch đại | – |
| k | phần quãng đường đi thêm mỗi khung | 0,25 / 0,02 |

**Thay số**
```text
Hằng thời gian:  giảm  −1/ln(0,75) = 3,5 khung ≈ 56 ms
                 tăng  −1/ln(0,98) = 49,5 khung ≈ 0,8 s
Người nói nhỏ RMS 1 500: G_đích = 6000/1500 = 4,0
    G: 1 → 1 + 3 × 0,02 = 1,06 → 1,06 + 2,94 × 0,02 ≈ 1,119 → ...
Tiếng hét RMS 12 000:     G_đích = 0,5;  G: 1 → 1 − 0,5 × 0,25 = 0,875
Bếp yên RMS 200 (≤ 250):  G_đích = 1, không khuếch đại tiếng nền
```

**Code** – `VT/src/audio/audio_filters.cpp:1011–1137`, hằng số `audio_config.h:209–224`
```cpp
if (frameRms <= AudioConfig::AGC_NOISE_GATE_RMS) return 1.0f;
float targetGain = clamp(targetRms_ / frameRms, minimumGain_, maximumGain_);
const float rate = targetGain < currentGain_ ? AGC_ATTACK_RATE /*0.25*/ : AGC_RELEASE_RATE /*0.02*/;
currentGain_ += (targetGain - currentGain_) * rate;
```

**Chuẩn giáo trình.** Điều khiển dải động với làm mượt một cực, hai hằng số attack/release: U. Zölzer (ed.), *DAFX: Digital Audio Effects*, 2nd ed., Wiley, 2011 (chương xử lý dải động); D. Giannoulis, M. Massberg, J. D. Reiss, "Digital Dynamic Range Compressor Design – A Tutorial and Analysis", *J. Audio Eng. Soc.*, 60(6), 2012. Phép cập nhật `G += (đích − G)·k` là trung bình trượt hàm mũ (EMA).

**Hỏi – đáp.** *Sao giảm nhanh tăng chậm?* — Tiếng to đột ngột phải hạ ngay kẻo vỡ; còn tăng nhanh thì một tiếng động nhỏ thoáng qua cũng bị khuếch đại thành ồn.

---

### CT-15 ★ Giới hạn mềm (soft limiter)

**Bản chất.** Dưới 28 000 giữ nguyên. Phần vượt ngưỡng bị nén theo một đường cong bão hoà: càng vượt nhiều thì càng bị nén mạnh, nhưng **không bao giờ chạm** 32 767. Nén mềm thay vì cắt cụt nên đỡ rè. Dùng cả khi ghi (sau AGC) lẫn khi phát loa (CT-31).

**Công thức** (giữ nguyên dấu, tính trên |x|)
```text
T = 28 000          H = 32 767 − T = 4 767
nếu |x| ≤ T:  |y| = |x|
nếu |x| > T:  e = |x| − T,   |y| = T + H × e / (e + H)
```
Vì `e / (e + H) < 1` với mọi e, nên `|y| < T + H = 32 767`.

**Thay số**
```text
20 000 → dưới ngưỡng → 20 000
30 000 → e = 2 000  → 28 000 + 4 767 × 2 000 / 6 767   ≈ 29 409
34 000 → e = 6 000  → 28 000 + 4 767 × 6 000 / 10 767  ≈ 30 656
60 000 → e = 32 000 → 28 000 + 4 767 × 32 000 / 36 767 ≈ 32 149
```

**Code** – `VT/src/audio/audio_filters.cpp:1477–1598`, `audio_config.h:234`
```cpp
const float headroom = PCM16_MAXIMUM_VALUE - threshold_;            // H
const float excess   = magnitude - threshold_;                      // e
compressedExcess = headroom * excess / (excess + headroom);
```

**Chuẩn giáo trình.** Bộ giới hạn với "đầu gối mềm" (soft knee) – khái niệm chuẩn trong Zölzer, *DAFX* và Giannoulis và cs. (2012). Đường cong `H·e/(e+H)` (dạng hữu tỉ `u/(1+u)`) là lựa chọn của đồ án: đơn giản, liên tục tại ngưỡng, tiệm cận mức tối đa.

---

### CT-16 ★ Nền nhiễu: hiệu chuẩn rồi theo dõi bằng EMA bất đối xứng

**Bản chất.** Board cần biết "bếp lúc im lặng ồn cỡ nào" để đặt ngưỡng tiếng nói. 50 khung đầu lấy trung bình; sau đó cập nhật dần, **hạ nhanh** khi bếp yên đi, **tăng chậm** khi bếp ồn lên, và bỏ qua khung nghi là tiếng nói hay va chạm.

**Công thức**
```text
Hiệu chuẩn (m ≤ 50 khung đầu):   N = (1/m) × Σ RMS_i
Theo dõi:                        N ← α × N + (1 − α) × RMS
    α = 0,85  nếu RMS < N   (yên hơn → hạ nhanh)
    α = 0,995 nếu RMS > N   (ồn hơn → tăng chậm)
    α = 0,95  nếu RMS = N
Kẹp N trong [100, 20 000]
Bỏ khung (không cập nhật) khi: đang có tiếng nói; cắt đỉnh; hiệu chuẩn mà RMS > 4 × 1 000;
                               theo dõi mà RMS > 2 × N
Hằng thời gian ≈ −1 / ln(α) khung
```

**Thay số**
```text
Hằng thời gian: hạ −1/ln(0,85) ≈ 6,2 khung ≈ 0,1 s;   tăng −1/ln(0,995) ≈ 200 khung ≈ 3,2 s
N = 1 000, khung RMS 400            → N = 0,85 × 1000 + 0,15 × 400     = 910
N = 1 000, khung RMS 1 500 (< 2 000) → N = 0,995 × 1000 + 0,005 × 1500 = 1 002,5
N = 1 000, khung RMS 2 500 (> 2 000) → bị từ chối, N giữ 1 000
```

**Code** – `VT/src/audio/noise_estimator.cpp:383–575`, hằng số `noise_estimator.h:720–770`
```cpp
if (frameRms < noiseFloorRms_)      alpha = LOWER_NOISE_ALPHA;    // 0.85
else if (frameRms > noiseFloorRms_) alpha = HIGHER_NOISE_ALPHA;   // 0.995
const float updated = alpha * noiseFloorRms_ + (1.0f - alpha) * frameRms;
```

**Chuẩn giáo trình.** Trung bình trượt hàm mũ (exponential moving average) – bộ lọc IIR bậc 1. Ý tưởng "bám nhanh xuống, lên chậm" cùng tinh thần với phương pháp thống kê cực tiểu: R. Martin, "Noise Power Spectral Density Estimation Based on Optimal Smoothing and Minimum Statistics", *IEEE Trans. Speech and Audio Processing*, 9(5), 2001. Code của đồ án là phiên bản đơn giản trên RMS, không phải nguyên thuật toán Martin.

---

### CT-17 ★ Ngưỡng bắt đầu nói và ngưỡng nhả (trễ theo mức – hysteresis)

**Bản chất.** Hai ngưỡng khác nhau: phải to hơn ngưỡng **cao** mới coi là bắt đầu nói, nhưng phải nhỏ hơn ngưỡng **thấp** mới coi là im. Giọng dao động quanh một ngưỡng sẽ không làm trạng thái bật/tắt liên tục.

**Công thức**
```text
T_nói = max( 3 × N_hd,  700 )
T_nhả = max( 0,65 × T_nói,  0,65 × 700 = 455 )
N_hd  = N, nhưng khi độ tin cậy bộ ước lượng < 0,5 (mới khởi động) thì N_hd = 1 000
Độ tin cậy năng lượng:  c = clamp( 0,5 × RMS / T_nói,  0,  1 )
```

**Thay số**
```text
N = 150 (phòng yên):    3N = 450   → T_nói = 700 (sàn),  T_nhả = 455
N = 500 (bếp thường):   3N = 1 500 → T_nói = 1 500,      T_nhả = 975
N = 1 200 (bếp ồn):     3N = 3 600 → T_nói = 3 600,      T_nhả = 2 340
Mới khởi động:          N_hd = 1 000 → T_nói = 3 000
RMS = T_nói → c = 0,5;   RMS = 2 × T_nói → c = 1,0
```

**Code** – `VT/src/config/audio_config.h:291–297`, `noise_estimator.cpp:686–725`, `voice_activity_detector.cpp:727–783`
```cpp
float threshold = effectiveNoiseFloor * multiplier;                          // × 3
if (threshold < AudioConfig::VAD_ABSOLUTE_MINIMUM_RMS) threshold = AudioConfig::VAD_ABSOLUTE_MINIMUM_RMS;   // 700
float releaseThresholdRms = speechThresholdRms * VAD_RELEASE_THRESHOLD_RATIO;                     // × 0,65
const float minimumRelease = AudioConfig::VAD_ABSOLUTE_MINIMUM_RMS * VAD_RELEASE_THRESHOLD_RATIO;  // 455
```

**Chuẩn giáo trình.** Phát hiện điểm đầu/cuối câu nói bằng **hai ngưỡng năng lượng** (ngưỡng trên và ngưỡng dưới): L. R. Rabiner, M. R. Sambur, "An Algorithm for Determining the Endpoints of Isolated Utterances", *Bell System Technical Journal*, 54(2), 1975. Ngưỡng thích nghi theo nền nhiễu là cách làm phổ biến trong VAD năng lượng.

---

### CT-18 ★ Trễ theo thời gian: xác nhận bắt đầu và kết thúc nói

**Bản chất.** Một khung to chưa đủ để kết luận có người nói (có thể là tiếng xoong). Phải **liên tiếp** vài khung. Kết thúc cũng vậy: phải im đủ lâu. Vì phải chờ đủ khung mới xác nhận, board lùi mốc bắt đầu lại, và luôn giữ sẵn 400 ms trước đó (pre-roll) để không mất âm đầu câu.

**Công thức / quy tắc**
```text
Bắt đầu:      ≥ 3 khung liên tiếp RMS ≥ T_nói          → 3 × 16 = 48 ms
              (RMS ≥ 1 800 – tiếng mạnh: chỉ cần 2 khung → 32 ms)
Kết thúc:     ≥ 8 khung liên tiếp dưới T_nhả  VÀ  im ≥ 700 ms   → max(128, 700) = 700 ms
Quá ngắn:     đoạn nói < 250 ms → bỏ, quay lại chờ
Tối đa:       25 000 ms
Pre-roll:     400 ms = 6 400 mẫu = 12 800 B = 25 khung
Lùi mốc:      t_bắt_đầu = t_xác_nhận − (k − 1) × T_khung
```

**Thay số**
```text
k = 3 → lùi (3 − 1) × 16 = 32 ms
Bếp thường (N = 500 → T_nói 1 500, T_nhả 975):
  khung RMS: 400 | 1700 1600 1900 → BẮT ĐẦU (lùi 32 ms) … 2200 | 900 900 … (≥ 44 khung ≈ 700 ms) → KẾT THÚC
```

**Code** – `VT/src/audio/voice_activity_detector.cpp:678–1197`
```cpp
const size_t required = isStrongSpeech(input) ? 2 : AudioConfig::VAD_ATTACK_FRAME_COUNT;   // 3
if (consecutiveSpeechFrameCount_ >= required) { confirmSpeechStart(now); }
const bool enoughReleaseFrames = consecutiveSilenceFrameCount_ >= 8;
const bool enoughSilenceTime   = trailingSilenceDurationMs >= 700;
if (enoughReleaseFrames && enoughSilenceTime) return confirmSpeechEnd(now, reason);
```

**Lưu ý chế độ bấm một lần.** Bộ ghi đặt `setManualStop(true)`: không tự dừng khi im lặng, chỉ dừng khi bấm lần hai hoặc đủ 25 s. Hai câu thật trong sổ tay chưa có log board nên chưa biết dừng theo cách nào.

**Chuẩn giáo trình.** "Hangover" và đếm khung liên tiếp là kỹ thuật chuẩn trong VAD; ví dụ khuyến nghị ITU-T G.729 Annex B (VAD cho mã hoá tiếng nói) và Rabiner–Sambur (1975).

**Hỏi – đáp.** *Vì sao cần cả 8 khung lẫn 700 ms?* — Phải đúng cả hai; 700 ms (≈ 44 khung) dài hơn 128 ms nên thời gian im mới là điều kiện quyết định, 8 khung là chốt chặn chống đếm sai khi đồng hồ nhảy.

---

### CT-19 ★ Dung lượng âm thanh

**Bản chất.** Số byte = số mẫu mỗi giây × số byte mỗi mẫu × số kênh × thời gian. Là cơ sở để biết vì sao phải ghi vào PSRAM.

**Công thức**
```text
B = fs × (n_bit / 8) × n_kênh × t          PCM16 mono 16 kHz: B = 32 000 × t
WAV: B_WAV = 44 + B
```

**Thay số**
```text
Câu 1: 32 000 × 2,368 = 75 776 B            Câu 2: 32 000 × 4,224 = 135 168 B
Ghi tối đa 25 s: 800 000 B — SRAM trong chỉ khoảng 320 KB → phải dùng PSRAM
Pre-roll 400 ms: 12 800 B      Bộ đệm vòng 1 s: 32 000 B
```

**Code** – `VT/src/config/audio_config.h:44, 326–350`
```cpp
constexpr size_t PCM_BYTES_PER_SECOND = SAMPLE_RATE_HZ * PCM_CHANNEL_COUNT * PCM_BYTES_PER_SAMPLE;   // 32 000
```

**Chuẩn giáo trình.** Điều chế xung mã PCM tuyến tính; định dạng WAV theo đặc tả RIFF WAVE của Microsoft/IBM (1991), phần đầu chuẩn 44 byte cho PCM.


---

## Chặng 3 – Gửi âm thanh lên gateway

### CT-20 ★ Số khung gửi và thời gian truyền

**Bản chất.** Board ghi **xong** vào PSRAM rồi mới gửi (không gửi trong lúc nói). Dữ liệu được cắt thành gói 1 024 byte, mỗi vòng `loop()` gửi đúng một gói để board vẫn kịp đọc nút, vẽ màn hình.

**Công thức**
```text
n_khung = ⌈ B / 1 024 ⌉          gói thứ i dài min(phần còn lại, 1 024)
t_truyền ≈ 8 × B / R             R: tốc độ Wi-Fi thực tế (bit/s)
```

**Thay số**
```text
Câu 1: ⌈75 776 / 1 024⌉  = 74 khung (chia vừa tròn, gói cuối cũng đủ 1 024 B)
Câu 2: ⌈135 168 / 1 024⌉ = 132 khung (cũng chia tròn)
Giả sử R = 5 Mbit/s: câu 1 ≈ 8 × 75 776 / 5 000 000 ≈ 0,12 s
Kiểm tra chéo: 148 khung xử lý × 512 B = 74 khung gửi × 1 024 B = 75 776 B
```

**Code** – `VT/src/voice/voice_manager.cpp:3404`, `VT/src/config/network_config.h:363`
```cpp
const size_t remaining = recordingPcmByteCount_ - nextUploadByteOffset_;
const size_t requested = remaining < config_.uploadChunkByteCount ? remaining : config_.uploadChunkByteCount;
```

**Chỗ dễ nhầm.** Báo cáo (chương 2 và Hình 3.15) đang viết "khung 20 ms (320 mẫu, 640 byte), gửi ngay không đợi nói xong". Code thật: ghi xong mới gửi, gói 1 024 B.

---

## Chặng 4 – Gateway nhận đủ và đối chiếu

### CT-21 ★ Ba phép kiểm tra số byte và đổi byte ra thời lượng

**Bản chất.** Gateway không tin mù quáng: mỗi gói phải chứa trọn mẫu 16 bit, tổng không được vượt con số board báo trước, và lúc kết thúc ba con số phải bằng nhau. Sai một chỗ là từ chối cả câu.

**Công thức**
```text
Mỗi gói:      len(gói) mod 2 = 0                 (trọn mẫu 2 byte)
              Σ byte đã nhận ≤ total_byte_count   (không vượt số báo trước)
Lúc kết thúc: total_byte_count = số byte board báo đã gửi = số byte thật trong bộ đệm
Thời lượng:   t = B / 32 000
```

**Thay số**
```text
Câu 1: 1 024 mod 2 = 0 ✔;  Σ = 75 776 ≤ 75 776 ✔;  75 776 = 75 776 = 75 776 ✔
       t = 75 776 / 32 000 = 2,368 s   → đúng dòng log "duration 00:02.368"
Câu 2: t = 135 168 / 32 000 = 4,224 s
```

**Code** – `VT/gateway/src/voice_gateway/protocol/audio_stream.py:168, 205–208, 341–353`
```python
if metadata.is_pcm16 and len(chunk) % PCM_BYTES_PER_SAMPLE != 0:   # gói lẻ byte
    self._fail(ERROR_INVALID_AUDIO, ...)
if len(self._buffer) + len(chunk) > metadata.total_byte_count:     # vượt số báo trước
    self._fail(ERROR_AUDIO_BYTE_COUNT_EXCEEDED, ...)
if self.received_byte_count != self.metadata.total_byte_count: raise ValueError(...)
```

Xác thực kết nối WebSocket dùng so sánh thời gian hằng số – xem CT-40.

---

## Chặng 5 – Whisper chuyển giọng nói thành chữ

### CT-22 ★ Hệ số thời gian thực (RTF)

**Bản chất.** Nhận dạng mất bao nhiêu giây cho mỗi giây âm thanh. RTF < 1 là nhanh hơn thời gian nói.

**Công thức**
```text
RTF = T_xử_lý / T_âm_thanh
```

**Thay số**
```text
Câu 1: 1,228 / 2,368 ≈ 0,52      (Whisper bỏ 0,464 s im lặng → phần nói thật 1,904 s)
Câu 2: 1,281 / 4,224 ≈ 0,30      (bỏ 1,280 s → phần nói thật 2,944 s)
```
Câu 2 dài gần gấp đôi nhưng chỉ tốn thêm 0,05 s: bộ lọc im lặng của Whisper đã cắt phần ngập ngừng, và một phần thời gian là chi phí cố định mỗi lần chạy.

**Chuẩn giáo trình.** Real-time factor – thước đo chuẩn của hệ nhận dạng tiếng nói.

---

### CT-23 ★ Độ tin cậy của Whisper

**Bản chất.** Whisper chấm cho mỗi đoạn một `avg_logprob` = trung bình logarit xác suất các token nó đã chọn. Lấy mũ e để đổi về thang 0–1; giá trị này chính là **trung bình nhân** xác suất các token. Nhiều đoạn thì lấy trung bình cộng các giá trị đó.

**Công thức**
```text
avg_logprob_s = (1/n) × Σ ln p_token                    (Whisper trả về cho đoạn s)
conf_s        = e^(avg_logprob_s) = (Π p_token)^(1/n)    (trung bình nhân xác suất)
confidence    = (1/S) × Σ conf_s                         (trung bình S đoạn), kẹp [0, 1]
```

**Thay số**
```text
Câu 1: confidence 0,874 → ln 0,874 ≈ −0,135   (rất chắc chắn)
Câu 2: confidence 0,526 → ln 0,526 ≈ −0,642   (kém chắc, khớp việc nghe sai "mồn", "hót")
```
Mốc so sánh: Whisper gốc mặc định coi `avg_logprob < −1,0` (tức confidence < 0,368) là giải mã thất bại và thử lại. Cả hai câu đều trên mốc đó.

**Code** – `VT/gateway/src/voice_gateway/stt/faster_whisper_service.py:309–325, 349`
```python
average_log_probability = _finite_float(getattr(raw, "avg_logprob", 0.0), fallback=0.0)
confidences.append(self._log_probability_to_confidence(average_log_probability))   # math.exp(...)
confidence = sum(confidences) / len(confidences) if confidences else 0.0
```

**Chuẩn giáo trình.** A. Radford và cs., "Robust Speech Recognition via Large-Scale Weak Supervision" (Whisper), OpenAI, 2022 – dùng `avg_logprob` làm tiêu chí chất lượng giải mã, ngưỡng mặc định −1. Trung bình nhân và logarit: toán xác suất cơ bản.

**Hỏi – đáp.** *Gateway có dùng con số này để chặn câu không?* — Không. Nó chỉ được ghi log và gửi kèm trong kết quả (`protocol/responses.py:155`); việc có coi là lệnh hay không do điểm khớp CT-24 quyết định.

---

## Chặng 6 – Câu này có phải lệnh thiết bị không?

### CT-24 ★ Điểm khớp lệnh (exact → contains → fuzzy), ngưỡng 0,78

**Bản chất.** Gateway so câu với danh sách câu mẫu của lệnh thiết bị theo ba bậc: trùng nguyên văn; chứa trọn một câu mẫu; hoặc giống nhau theo ký tự. Bậc mờ chỉ được chấp nhận khi điểm ≥ 0,78, riêng XÁC NHẬN và HUỶ đòi 1,0. Các ngưỡng này ngăn một câu hỏi bị hiểu nhầm thành lệnh.

**Công thức**
```text
Chuẩn hoá: chữ thường, bỏ dấu câu → bỏ câu nói lặp đôi → bỏ từ đệm đầu/cuối ("ơi", "đi", "nhé"…)
Bậc 1 – nguyên văn:   điểm = 1,0
(có từ phủ định như "không", "đừng" → UNKNOWN ngay)
Bậc 2 – chứa câu mẫu: chọn câu mẫu dài nhất nằm trọn trong câu nói
                      điều kiện: số từ câu mẫu / số từ nội dung > 0,4
                      độ phủ = số ký tự câu mẫu / số ký tự câu nói
                      điểm   = min( 0,98,  0,86 + 0,12 × độ phủ )        (luôn ≥ 0,86)
Bậc 3 – mờ:           ratio  = 2M / T
                      điểm   = min( 1,  ratio + min(0,08,  0,03 × số_từ_khoá_trúng) )
                      là lệnh khi điểm ≥ max( 0,78,  ngưỡng riêng của lệnh )
Ngưỡng riêng: âm lượng, loa, chuyển món, trợ giúp… = 0,72 → ngưỡng thực 0,78
              XÁC NHẬN, HUỶ = 1,0 → bậc mờ **không bao giờ** sinh ra hai lệnh này
```

**Thành phần**

| Ký hiệu | Nghĩa |
|---|---|
| M | tổng số ký tự của các đoạn trùng nhau (theo thứ tự) giữa hai chuỗi |
| T | tổng độ dài hai chuỗi |
| từ khoá trúng | số từ khoá của lệnh xuất hiện nguyên từ trong câu, mỗi từ +0,03, tối đa +0,08 |

**Thay số (đã chạy lại bằng chính code)**
```text
Câu 1: "công thức bánh mì đặc biệt" (26 ký tự) vs "tăng âm thanh" (13 ký tự)
       M = 7, T = 39 → ratio = 14 / 39 = 0,359;  không trúng từ khoá → điểm 0,359 < 0,78 → UNKNOWN
Câu 2: "các mồn ăn đồ uống hót nhất hiện nay" (36) vs "đồng ý chọn món này" (19)
       M = 11, T = 55 → ratio = 22 / 55 = 0,40 → UNKNOWN
       (câu mẫu gần nhất thuộc lệnh XÁC NHẬN, ngưỡng thực của nó là 1,0 – cách rất xa)
Kể cả cộng thưởng tối đa 0,08, câu 1 cũng chỉ 0,439 – còn rất xa ngưỡng.

Các ví dụ khác (chạy thật):
"giảm âm lượng đi"            → bỏ "đi" → trùng "giảm âm lượng" → bậc 1, điểm 1,0, VOLUME_DOWN
"tôi đồng ý chọn món này nhé" → bỏ "nhé" → chứa "đồng ý chọn món này" (19/23 ký tự = 0,826)
                                → bậc 2, điểm 0,86 + 0,12 × 0,826 = 0,959, CONFIRM
"làm ơn giảm âm lượng giúp tôi với nhé" → câu mẫu chiếm quá ít từ, bậc mờ cũng không đạt → UNKNOWN
```

**Code** – `VT/gateway/src/voice_gateway/nlu/command_matcher.py:56–61, 224–282`
```python
similarity = SequenceMatcher(None, text, item.normalized, autojunk=False).ratio()   # 2M/T
hits = sum(1 for keyword in self._keywords[item.definition.command] if keyword in padded)
confidence = min(1.0, similarity + min(MAXIMUM_KEYWORD_BONUS, hits * KEYWORD_BONUS_PER_HIT))
if confidence < max(self.fuzzy_threshold, item.definition.minimum_confidence): return _UNKNOWN_MATCH
```

**Chuẩn giáo trình.** `difflib.SequenceMatcher.ratio()` của Python = 2M/T, dựa trên thuật toán so khớp mẫu Ratcliff/Obershelp (J. W. Ratcliff, D. E. Metzener, "Pattern Matching: The Gestalt Approach", *Dr. Dobb's Journal*, 1988). Phần thưởng từ khoá và ngưỡng 0,78 do đồ án tự chọn.

**Hỏi – đáp.**
- *Sao 0,78 mà không 0,5?* — Ngưỡng thấp thì câu hỏi bếp dễ bị hiểu thành lệnh; 0,78 vẫn cho qua các biến thể nhỏ do Whisper nghe lệch (vài ký tự) nhưng chặn câu khác nghĩa.
- *Sao XÁC NHẬN và HUỶ khắt khe hơn?* — Hai lệnh này dẫn tới thao tác ghi (chốt, huỷ) nên không được đoán mò; chỉ nhận khi nói đúng hoặc chứa trọn câu mẫu.
- *Bậc 2 có bỏ qua ngưỡng riêng không?* — Có: code hiện tại không so điểm bậc 2 với ngưỡng riêng, nên "tôi đồng ý chọn món này nhé" vẫn thành CONFIRM với 0,959. Đây là chủ ý (chứa trọn câu mẫu là đủ chắc), nhưng nên biết để trả lời nhất quán.

---

## Chặng 7 – Chọn công cụ: luật hay Ollama

Không có công thức, chỉ có phép đo thời gian và một giới hạn:
```text
Câu 1 (luật khớp "công thức" + tên món):          1,653 − 1,640 = 0,013 s
Câu 2 (luật có "hot nhất", Whisper ra "hót nhất"
       nên trượt → Ollama tự chọn get_food_trends): 6,955 − 4,860 ≈ 2,095 s
MAX_TOOL_ROUNDS = 1: LLM được gọi công cụ tối đa 1 vòng   (api/dependencies.py:45)
```
Đã thử bằng code: nếu Whisper nghe đúng "hot nhất" thì luật chọn ngay `get_food_trends`, tiết kiệm khoảng 2 s.

---

## Chặng 8 – Chạy công cụ (câu 1: công thức món)

### CT-25 ★ Định lượng cho N phần

**Bản chất.** Bảng `recipe` lưu định lượng cho **một phần** (`qty_per_unit`). Hỏi "công thức" thì đọc nguyên giá trị đó; hỏi "làm N phần" thì nhân lên.

**Công thức**
```text
định_lượng_j(N) = c_ij × N          c_ij: lượng nguyên liệu j cho 1 phần món i
```

**Thay số**
```text
Câu 1 hỏi "công thức" → N = 1 → đọc đúng qty_per_unit
"Làm 3 phần trà sữa cần bao nhiêu sữa?" (0,2 L/ly) → 0,2 × 3 = 0,6 L
Thời gian công cụ (chủ yếu là hỏi Pi qua Wi-Fi): 2,165 − 1,653 = 0,512 s
```

**Code** – `VT/services/kitchen_mcp/src/kitchen_mcp/data_source.py:610`
```python
"required_quantity": qty_per_unit * servings
```

Câu 2 ở chặng này chạy phân tích xu hướng – xem Phần B (CT-33 → CT-38).

---

## Chặng 10 – Piper tạo giọng nói, gateway cất file

### CT-26 ☆ Số mẫu sau khi đổi tần số

**Bản chất.** Piper (`vi_VN-vais1000-medium`) sinh âm ở 22 050 Hz, board phát ở 16 000 Hz. Cùng một khoảng thời gian thì số mẫu tỉ lệ với tần số lấy mẫu.

**Công thức**
```text
N_đích = round( N_nguồn × f_đích / f_nguồn )
```

**Thay số**
```text
1 s:  22 050 × 16 000 / 22 050 = 16 000 mẫu
3 s:  66 150 → 48 000 mẫu
```

---

### CT-27 ☆ Lọc thông thấp FIR (sinc × cửa sổ Kaiser) rồi nội suy tuyến tính

**Bản chất.** Hạ về 16 kHz thì giới hạn Nyquist mới chỉ còn 8 kHz. Phần 8–11 kHz trong âm 22 050 Hz nếu để nguyên sẽ gập xuống thành tạp âm. Vì vậy phải lọc bỏ phần trên 7 600 Hz trước, rồi mới lấy mẫu ở vị trí mới bằng nội suy tuyến tính.

**Công thức**
```text
f_c (chuẩn hoá theo mẫu nguồn) = 0,475 × f_đích / f_nguồn
h[k] = 2·f_c · sinc( 2·f_c · (k − (M−1)/2) ) · w_Kaiser[k],   k = 0 … M−1
h    ← h / Σh                                     (độ lợi tại 0 Hz = 1)
y    = h * x                                       (tích chập)
Sau đó: nội suy tuyến tính tại các vị trí mẫu mới
```

**Thành phần**

| Ký hiệu | Nghĩa | Trong dự án |
|---|---|---|
| M | số hệ số bộ lọc (số lẻ → pha tuyến tính, tâm ở k = 64) | 129 |
| β | tham số cửa sổ Kaiser (càng lớn, dải chặn càng sâu) | 8 |
| 0,475 | tỉ lệ cắt so với tần số đích | 7 600 Hz |

**Thay số**
```text
f_c = 0,475 × 16 000 / 22 050 ≈ 0,3447 (chu kỳ/mẫu nguồn) → × 22 050 = 7 600 Hz < 8 000 Hz (an toàn 400 Hz)
```

**Code** – `VT/gateway/src/voice_gateway/tts/piper_service.py:64–66, 113, 346`
```python
cutoff = RESAMPLE_FILTER_CUTOFF_RATIO * target_sample_rate_hz / source_sample_rate_hz
offsets = np.arange(taps) - (taps - 1) / 2.0
kernel = 2.0 * cutoff * np.sinc(2.0 * cutoff * offsets) * np.kaiser(taps, 8.0)
kernel /= kernel.sum()
resampled = np.interp(target_positions, source_positions, signal)   # nội suy tuyến tính
```

**Chuẩn giáo trình.** Thiết kế FIR bằng phương pháp cửa sổ, cửa sổ Kaiser: J. F. Kaiser, "Nonrecursive Digital Filter Design Using the I0-sinh Window Function", *Proc. IEEE ISCAS*, 1974; Oppenheim & Schafer (2010), chương thiết kế bộ lọc. Lấy mẫu lại: J. O. Smith III, *Digital Audio Resampling Home Page*, CCRMA. Đồ án dùng cách đơn giản "lọc rồi nội suy tuyến tính", không dùng bộ lấy mẫu lại đa pha – đủ tốt cho giọng nói.

---

### CT-28 ☆ Phần đầu WAV và kích thước file

**Bản chất.** File WAV = 44 byte mô tả định dạng + dữ liệu PCM. Board kiểm tra từng trường trước khi phát (CT-30).

**Công thức**
```text
byteRate   = fs × n_kênh × n_bit / 8   = 16 000 × 1 × 16 / 8 = 32 000
blockAlign = n_kênh × n_bit / 8        = 2
B_WAV      = 44 + 2 × N_đích = 44 + 32 000 × t_trả_lời
```

**Thay số**
```text
Câu trả lời 3 s → 48 000 mẫu → 44 + 96 000 = 96 044 B
```

**Code** – `VT/src/audio/wav_format.h:216–230` (định nghĩa), kiểm tra ở `validateWav`

**Chuẩn giáo trình.** Đặc tả RIFF WAVE (Microsoft/IBM, *Multimedia Programming Interface and Data Specifications 1.0*, 1991).

---

### CT-29 ☆ Kho âm thanh trong RAM

**Bản chất.** File trả lời nằm trong RAM của gateway chờ board tải; có giới hạn để không ăn hết bộ nhớ.

```text
Tối đa 64 file,  tổng ≤ 32 MiB = 33 554 432 B,  mỗi file sống 300 s
32 MiB / 64 = 512 KiB trung bình mỗi file ≈ 16 s âm thanh
```
**Code** – `VT/gateway/src/voice_gateway/audio_store/in_memory.py:33–35`

---

## Chặng 11 – Board tải file trả lời

### CT-30 ★ Điều kiện nhận file

**Bản chất.** Board chỉ tin file khi mọi con số khớp nhau: dung lượng máy chủ báo, dung lượng đã hẹn trong kết quả, dung lượng thật nhận được, và phần đầu WAV đúng định dạng board phát được.

**Công thức**
```text
Content-Length = audio_byte_count (hẹn trong kết quả)
byte thật      = audio_byte_count  ≤ 2 MiB = 2 097 152 B
WAV: PCM, 1 kênh, 16 000 Hz, 16 bit, byteRate = 32 000, blockAlign = 2
Thời lượng tối đa = (2 097 152 − 44) / 32 000 ≈ 65,5 s
Hạn chờ tải: 30 s
```

**Code** – `VT/voice_assistant_edge_ai.ino:986–1005`, `VT/src/network/audio_response_client.cpp:51–100`, `VT/src/config/network_config.h:323–329`
```cpp
const int contentLength = httpClient.getSize();
if (contentLength > 0 && (size_t) contentLength != responseAudioExpectedByteCount) { /* content_length_mismatch */ }
if (actualByteCount != expectedByteCount) return false;
const Audio::WavValidationResult validation = Audio::validateWav(source, actualByteCount, true);
```

---

## Chặng 12 – Phát ra loa

### CT-31 ★ Đổi dB ↔ hệ số, âm lượng dạng số nguyên Q8

**Bản chất.** Tai nghe theo thang logarit, nên âm lượng được định nghĩa bằng dB rồi đổi ra hệ số nhân. Hệ số được lưu dạng **Q8** (nhân 256 rồi làm tròn thành số nguyên) để vi điều khiển nhân bằng số nguyên, nhanh và không cần số thực. 60 % là mức gốc 0 dB.

**Công thức**
```text
dB(v) = (v − 60) × 0,15   nếu v ≥ 60 %      (mỗi 10 % thêm 1,5 dB, tối đa +6 dB)
dB(v) = (v − 60) × 0,30   nếu v < 60 %      (mỗi 10 % bớt 3 dB)
k     = 10^(dB / 20)
g_Q8  = round(256 × k)                       (256 nghĩa là ×1,0)
y     = x × g_Q8 / 256    → rồi qua giới hạn mềm CT-15
t_phát = (B_WAV − 44) / 32 000
```

**Thay số**
```text
 10 %: −15 dB → k 0,178 → g 46
 30 %:  −9 dB → k 0,355 → g 91
 60 %:   0 dB → k 1,000 → g 256   ← lúc chạy hai câu thật: mẫu giữ nguyên
 80 %:  +3 dB → k 1,413 → g 362
100 %:  +6 dB → k 1,995 → g 511   (+6 dB ≈ gấp đôi biên độ)
```

**Code** – `VT/src/audio/audio_player.cpp:1369–1390, 680–700`
```cpp
const float decibel = volumePercent >= 60 ? (volumePercent - 60) * 0.15f : (volumePercent - 60) * 0.30f;
return lroundf(256.0f * powf(10.0f, decibel / 20.0f));
int32_t adjusted = sample * PLAYBACK_GAIN_NUMERATOR / PLAYBACK_GAIN_DENOMINATOR;   // × g / 256
```

**Chuẩn giáo trình.** Decibel biên độ `20·log10`; số dấu phẩy tĩnh định dạng Q (Qm.n) trong xử lý số trên vi điều khiển. Chân SD của bộ khuếch đại được bật trước 20 ms để tránh tiếng "bụp".

**Chỗ dễ nhầm.** Code nhân rồi **chia 256** (cắt phần lẻ về phía 0), không phải `>> 8` (cắt về phía âm vô cùng). Với số dương hai cách như nhau; với số âm có thể lệch 1 đơn vị – không nghe thấy được.

---

## Tổng kết một lượt hỏi

### CT-32 ★ Phân rã độ trễ phía gateway

**Công thức**
```text
T_gateway = T_Whisper + T_chọn_công_cụ + T_công_cụ + T_Piper_và_gửi
```

**Thay số**
```text
Câu 1: 1,228 + 0,013 + 0,512 + 0,974 ≈ 2,73 s
Câu 2: 1,281 + 2,095 + 0,160 + 1,062 ≈ 4,60 s
Chênh: 4,60 − 2,73 = 1,87 s
  = (2,095 − 0,013)  Ollama thay cho luật       +2,08 s
  + (0,160 − 0,512)  công cụ SQLite laptop nhanh hơn hỏi Pi   −0,35 s
  + phần còn lại (Whisper, Piper)                +0,14 s
```
Đây là **lần đo để học**; số liệu đưa vào báo cáo (mục 3.6.2) đo riêng theo kế hoạch.

---

# PHẦN B. PHÂN TÍCH XU HƯỚNG MÓN ĂN (chặng 8 của câu 2)

> Toàn bộ phần này là **thiết kế của đồ án** (heuristic), không có công thức sẵn trong giáo trình, trừ CT-36 dùng một độ đo có tên chuẩn. Khi bị hỏi, nói rõ đây là quy tắc tự đặt và lý do của từng con số.

### CT-33 ★ Hai cửa sổ thời gian

**Bản chất.** Kỳ hiện tại dùng để đếm và xếp hạng; kỳ trước **chỉ** để biết món có mới xuất hiện không.

**Công thức**
```text
kỳ hiện tại = [now − W, now]          kỳ trước = [now − 2W, now − W)        W = 14 ngày (cho phép 1–30)
Chỉ nạp bài trong 2W = 28 ngày;  bài có thời điểm > now + 1 giờ bị bỏ (sai giờ)
is_new = (số lần nhắc trong kỳ trước = 0)
```

**Code** – `VT/services/kitchen_mcp/src/kitchen_mcp/trends/analysis.py:87–140`
```python
window_start   = now - timedelta(days=window_days)
previous_start = window_start - timedelta(days=window_days)
"is_new": cluster.previous_count == 0,
```

**Chỗ dễ nhầm.** Không phải "so 14 ngày này với 14 ngày trước" để tính tăng trưởng – kỳ trước không góp điểm.

---

### CT-34 ★ Điều kiện để thành xu hướng

```text
n_bài ≥ 2   VÀ   n_nguồn ≥ 2
```
Một bài lẻ, hoặc một trang tự đăng nhiều lần, không thành xu hướng.

---

### CT-35 ★ Điểm xu hướng

**Bản chất.** Càng nhiều bài, càng nhiều bài có từ "gây sốt/viral…", và đặc biệt càng nhiều **nguồn độc lập** thì càng là xu hướng thật. Mỗi nguồn thêm được 2 điểm vì đó là dấu hiệu mạnh nhất. Bằng điểm thì món có bài mới nhất đứng trước.

**Công thức**
```text
Điểm = n_bài + n_tín_hiệu + 2 × (n_nguồn − 1)
```

| Ký hiệu | Nghĩa |
|---|---|
| n_bài | số bài nhắc món trong kỳ hiện tại (đã bỏ tiêu đề trùng) |
| n_tín_hiệu | số bài có từ: gây sốt, trào lưu, hot trend, viral, đổ xô, xếp hàng, hút khách, thịnh hành, hot… |
| n_nguồn | số trang/báo khác nhau |

**Thay số (dữ liệu thật, `food_trends.db`, 218 bài trong kỳ)**
```text
croissant kẹp giò chả: 10 + 10 + 2 × (10 − 1) = 38   (mới)
trà sữa:                4 +  3 + 2 × (4 − 1)  = 13
matcha biscoff:         4 +  3 + 2 × (3 − 1)  = 11   (mới)
```

**Code** – `trends/analysis.py:49–51`
```python
return len(self.current) + self.signal_count + 2 * (len(self.publishers) - 1)
```

---

### CT-36 ★ Gộp các cách viết của cùng một món (độ trùng ≥ 60 %)

**Bản chất.** Báo viết "bánh sừng bò kẹp chả lụa", báo khác viết "croissant kẹp giò chả" – vẫn là một món. Đưa tên về khoá chuẩn (đổi từ đồng nghĩa, bỏ từ xuất xứ/kiểu), rồi so tập từ. Chia cho tập **nhỏ hơn** để tên ngắn nằm gần trọn trong tên dài vẫn được gộp.

**Công thức**
```text
cùng món ⇔ head_A = head_B   VÀ   |K_A ∩ K_B| / min(|K_A|, |K_B|) ≥ 0,6
```

**Thay số**
```text
"bánh sừng bò kẹp chả lụa"  → đổi đồng nghĩa, bỏ "kẹp" → head croissant, K = {croissant, giò, chả}
"croissant kẹp giò chả"      → head croissant, K = {croissant, giò, chả}
giao 3 / min 3 = 1,0 ≥ 0,6 → cùng món
"bún bò" vs "bún chả": giao {bún} = 1 / 2 = 0,5 < 0,6 → khác món
```

**Code** – `trends/extraction.py:110–172`
```python
overlap = len(key_a & key_b)
return overlap / min(len(key_a), len(key_b)) >= 0.6
```

**Chuẩn giáo trình.** `|A ∩ B| / min(|A|, |B|)` là **hệ số chồng lấp Szymkiewicz–Simpson** (overlap coefficient), một độ đo tương đồng tập hợp có tên chuẩn, khác hệ số Jaccard `|A ∩ B| / |A ∪ B|`. Ngưỡng 0,6 do đồ án chọn.

**Hỏi – đáp.** *Sao không dùng Jaccard?* — Jaccard phạt tên dài: "trà sữa trân châu đường đen" và "trà sữa" chỉ được 2/6 ≈ 0,33; overlap coefficient cho 2/2 = 1,0, đúng ý "cùng là trà sữa".

---

### CT-37 ☆ Độ mới của dữ liệu và thời gian lưu

```text
h = (now − t_lần_thu_gần_nhất) / 3 600          stale ⇔ h > 48
Bài cũ hơn 60 ngày bị xoá
Câu 2: thu lần cuối 13:26, hỏi lúc 18:20 → h ≈ 4,9 giờ < 48 → chưa cũ
Thời gian chạy công cụ: 7,115 − 6,955 = 0,16 s
```
**Code** – `trends/analysis.py:146–179`, `trends/store.py:22`

---

### CT-38 ☆ Hạn mức YouTube Data API

```text
Chi phí/ngày = 2 truy vấn × 100 đơn vị = 200 đơn vị
200 / 10 000 = 2 % hạn mức miễn phí;  tối đa 100 lệnh search.list/ngày
```
**Chuẩn.** Tài liệu Google YouTube Data API v3: `search.list` tốn 100 đơn vị, hạn mức mặc định 10 000 đơn vị/ngày.


---

# PHẦN C. BẢO MẬT (chặng 0, chặng 4 và tin MQTT)

### CT-39 ★ HMAC-SHA256

**Bản chất.** Chữ ký = băm (khoá bí mật + thông điệp). Không có khoá thì không tạo được chữ ký đúng; sửa một byte thông điệp thì chữ ký đổi hoàn toàn. Dùng để chứng minh tin đến từ đúng bên và không bị sửa.

**Công thức**
```text
HMAC(K, m) = H( (K' ⊕ opad) ‖ H( (K' ⊕ ipad) ‖ m ) )
H = SHA-256 (đầu ra 32 byte = 64 ký tự hex);  K' = khoá đệm đủ 64 byte
ipad = 0x36 lặp lại,  opad = 0x5C lặp lại;  ‖ nối chuỗi;  ⊕ XOR
```

**Ba chỗ dùng trong dự án**

| Chỗ dùng | Thông điệp được ký | Khoá |
|---|---|---|
| Tin MQTT đơn mới (kiosk → bếp, trợ lý) | chuỗi `payload` JSON có `ts` | `MQTT_SHARED_SECRET` |
| Phản hồi tìm gateway (chặng 0) | `"TLB-GATEWAY|1|<nonce>|<port>"` | `GATEWAY_TOKEN` |

**Code**
```python
# SK/backend/mqtt_security.py – ký tin MQTT, phong bì v2
return hmac.new(_secret_bytes(secret), payload_text.encode("utf-8"), hashlib.sha256).hexdigest()
# VT/gateway/src/voice_gateway/discovery.py:38–55 – ký phản hồi tìm gateway
message = f"{REPLY_PREFIX}|{PROTOCOL_VERSION}|{nonce}|{port}".encode("ascii")
```
```cpp
// VT/src/network/order_notifier.cpp:105–178 – thiết bị tự tính lại bằng mbedTLS
mbedtls_md_hmac(info, secret_, strlen(secret_), message, length, digest);   // 32 byte → 64 hex
```

**Chuẩn giáo trình.** H. Krawczyk, M. Bellare, R. Canetti, **RFC 2104** "HMAC: Keyed-Hashing for Message Authentication", 1997; NIST **FIPS 198-1** (HMAC); NIST **FIPS 180-4** (SHA-256).

---

### CT-40 ★ So sánh thời gian hằng số

**Bản chất.** So sánh thường dừng ở ký tự sai đầu tiên, nên đo thời gian phản hồi là đoán được từng ký tự đúng. So sánh hằng số luôn chạy hết chiều dài.

**Công thức**
```text
d = (a_0 ⊕ b_0) OR (a_1 ⊕ b_1) OR … OR (a_{n−1} ⊕ b_{n−1})          a = b ⇔ d = 0
Đoán từng ký tự hex: tối đa 64 × 16 = 1 024 lần thử  thay vì  16^64 = 2^256
```

**Code**
```cpp
// VT/src/network/order_notifier.cpp – trên thiết bị
uint8_t diff = 0;
for (size_t i = 0; i < 64; ++i) diff |= expected[i] ^ signature[i];
```
```python
# VT/gateway/src/voice_gateway/api/websocket.py:131 – token Bearer, băm trước để hai chuỗi luôn dài 32 byte
authenticated = hmac.compare_digest(hashlib.sha256(supplied_token.encode()).digest(),
                                    hashlib.sha256(expected_token.strip().encode()).digest())
```

**Chuẩn.** Tài liệu Python `hmac.compare_digest`; token Bearer theo **RFC 6750**. Băm SHA-256 trước khi so giúp hai chuỗi luôn bằng độ dài, không lộ độ dài token thật.

---

### CT-41 ☆ Cửa sổ thời gian chống phát lại (MQTT)

```text
Từ chối nếu   ts > now + 30   HOẶC   now − ts > 120          (giây Unix)
now = 1 000 000:  ts = 999 950 → nhận;  ts = 999 850 → "stale_message";  ts = 1 000 040 → từ chối
```
**Code** – `SK/backend/mqtt_security.py` (`verify_message`), kiosk gọi với `max_age_seconds=120`.
Thiết bị trợ lý không có đồng hồ đồng bộ nên không kiểm tra `ts`, thay vào đó bỏ qua tin trùng mã đơn vừa báo (`order_notifier.cpp:95`).

---

### CT-42 ☆ Nonce khi tìm gateway (chặng 0)

```text
TLB-DISCOVER 1 <nonce>       nonce = 32 ký tự hex = 128 bit ngẫu nhiên
Xác suất đoán trúng: 2^−128 ≈ 2,9 × 10^−39
```
Chữ ký trả về gắn với đúng nonce đó, nên kẻ giả mạo không dùng lại được câu trả lời cũ.

---

# PHẦN D. NGHIỆP VỤ QUÁN (kiosk và bếp)

> Các phép tính số học đơn giản; điểm cần nắm là **dữ liệu lấy ở đâu** và **trường hợp biên**.

### CT-43 ★ Tổng tiền đơn và số tiền trên mã QR
```text
Tổng = Σ p_i × q_i           2 trà sữa × 35 000 + 1 bánh mì × 25 000 = 95 000 đ
Mã đơn DH + 8 chữ số → 10^8 = 100 triệu giá trị
```
**Code** – `SK/kiosk_app/bridge.py:1418` (tổng), `:1385` (URL QR SePay mang `amount` và `des` = mã đơn), `SK/servers/webhook_server.py:34` (mẫu `DH\d{8}`).

### CT-44 ★ Trừ kho theo công thức món
```text
R_j = Σ_{món i trong đơn} c_ij × q_i
Tồn_j ← max(0, Tồn_j − R_j)                 (không cho âm)
Thiếu_j = R_j − Tồn_j  nếu R_j > Tồn_j       (vẫn chốt đơn vì khách đã trả, ghi cảnh báo)
Sắp hết ⇔ Tồn_j ≤ Ngưỡng_j

Đơn 2 trà sữa (0,2 L sữa, 30 g trân châu/ly) + 1 cà phê sữa (0,05 L sữa):
  Sữa       R = 0,2 × 2 + 0,05 × 1 = 0,45 L;  tồn 1,0 → 0,55 L
  Trân châu R = 30 × 2 = 60 g;  tồn 40 g → thiếu 20 g, tồn về 0, cảnh báo
```
**Code** – `SK/backend/database.py:524–613`, trong một giao dịch `BEGIN IMMEDIATE`:
```python
required[ingredient_id]["required"] += float(row["qty_per_unit"]) * item["qty"]
conn.execute("UPDATE ingredient SET quantity = MAX(0, quantity - ?) WHERE id = ?", ...)
```

### CT-45 ★ Doanh thu theo kỳ
```text
Doanh thu = Σ total_amount  của đơn PAID trong kỳ
Mốc thời gian = COALESCE(closed_at, created_at)   (lúc chốt; đơn cũ chưa có thì lấy lúc tạo)
Kỳ: hôm nay | 7 ngày gần nhất (hôm nay + 6 ngày trước) | tháng này | năm nay
3 đơn PAID 95 000 + 40 000 + 65 000, 1 đơn EXPIRED 50 000 → 200 000 đ, 3 đơn
```
**Code** – `SK/backend/database.py:673–719`

### CT-46 ☆ Đơn chờ thanh toán quá hạn
```text
PENDING và created_at ≤ now − 10 phút  →  EXPIRED       (tiền về sau đó → LATE_PAID)
```
**Code** – `SK/backend/database.py:387–404`

### CT-47 ★ Thời gian chờ của đơn bếp
```text
t_chờ = ⌊ (now − created_at) / 60 ⌋ phút          trễ ⇔ t_chờ ≥ 15
10:02:40 → 10:20:10 = 1 050 s → ⌊17,5⌋ = 17 phút → trễ
```
**Code** – `VT/services/kitchen_mcp/src/kitchen_mcp/data_source.py:722–752`, `config.py:37`

### CT-48 ★ Nhu cầu nguyên liệu của các đơn đang chờ
```text
D_j = Σ_{đơn chờ} Σ_{món} c_ij × q          Thiếu_j = max(D_j − Tồn_j, 0)          Đủ ⇔ mọi Thiếu_j = 0
```
**Code** – `data_source.py:933, 1067`

> **Lỗi logic đã biết (chưa sửa).** Kho đã bị trừ ngay khi đơn thành PAID (CT-44). Đơn đang chờ bếp đều đã PAID, nên khi so nhu cầu của chúng với tồn kho **hiện tại** thì nguyên liệu bị tính **hai lần**. Nếu bị hỏi: chức năng này đang trả lời "tồn kho hiện tại có đủ làm lại các đơn chờ không"; hướng sửa là so với tồn kho trước khi trừ, hoặc coi nhu cầu đã được trừ.

---

# PHẦN E. TỔNG HỢP

## E.1 Bảng tra nhanh hằng số

| Đại lượng | Giá trị | CT | File |
|---|---|---|---|
| Tần số lấy mẫu | 16 000 Hz | 01 | `audio_config.h:25` |
| Tần số SCK | 64 × fs = 1,024 MHz | 02 | báo cáo (2.1), (2.2) |
| Byte/giây | 32 000 | 19 | `audio_config.h:44` |
| Khung xử lý | 256 mẫu = 16 ms | 05 | `audio_config.h:91, 134` |
| Khung gửi | 1 024 B | 20 | `network_config.h:363` |
| Ghi tối đa | 25 s = 800 000 B | 04, 19 | `voice_state.h:456` |
| Pre-roll | 400 ms = 12 800 B | 18 | `audio_config.h:326` |
| Khử DC | R = 0,995, f_c ≈ 12,7 Hz | 07 | `audio_config.h:186` |
| Lọc thông cao | 80 Hz, α ≈ 0,9695 | 08 | `audio_config.h:199` |
| AGC | mục tiêu 6 000; G 0,5–4; k 0,25/0,02; cổng 250 | 14 | `audio_config.h:209–224` |
| Giới hạn mềm | T = 28 000, H = 4 767 | 15 | `audio_config.h:234` |
| Cắt đỉnh | ≥ 32 000, từ 3 mẫu | 13 | `audio_config.h:253–256` |
| Nền nhiễu | đầu 1 000; [100; 20 000]; α 0,85/0,995; 50 khung; bỏ > 2N | 16 | `noise_estimator.h:720–770` |
| VAD | T = max(3N, 700); nhả 0,65; mạnh 1 800; 3 (2) khung; 8 khung + 700 ms; ≥ 250 ms | 17, 18 | `audio_config.h:291–319` |
| Hạn chờ trạng thái | 5 / 25 / 15 / 30 / 60 / 30 / 10 s | 04 | `voice_state.h:436–510` |
| Ngưỡng lệnh | 0,78 (XÁC NHẬN, HUỶ: 1,0); thưởng 0,03/từ, tối đa 0,08; bậc 2: 0,86 + 0,12 × độ phủ | 24 | `command_matcher.py:44–61` |
| Số vòng gọi công cụ | 1 | – | `api/dependencies.py:45` |
| Piper | 22 050 → 16 000 Hz; FIR 129, Kaiser 8, cắt 7 600 Hz | 26, 27 | `piper_service.py:64–66` |
| Kho âm thanh | 64 file; 32 MiB; 300 s | 29 | `audio_store/in_memory.py:33–35` |
| Tải file | ≤ 2 MiB (≈ 65,5 s); 30 s | 30 | `network_config.h:323–329` |
| Âm lượng | 60 % = 0 dB; +1,5 dB/10 % trên; −3 dB/10 % dưới | 31 | `audio_player.cpp:1369` |
| Chống phát lại | tương lai ≤ 30 s; cũ ≤ 120 s | 41 | `mqtt_security.py` |
| Nonce | 128 bit | 42 | `discovery.py` |
| Hết hạn trả tiền | 10 phút | 46 | `database.py:387` |
| Đơn trễ | ≥ 15 phút | 47 | `kitchen_mcp/config.py:37` |
| Xu hướng | 14 ngày; ≥ 2 bài, ≥ 2 nguồn; cũ > 48 h; giữ 60 ngày; gộp ≥ 0,6 | 33–37 | `trends/` |

## E.2 Mười chỗ dễ nhầm nhất

1. **Ba loại khung**: xử lý 256 mẫu/16 ms; gửi 1 024 B/32 ms; hằng số 20 ms không được dùng (CT-05).
2. **Ghi xong mới gửi**, không gửi trong lúc nói (CT-20). Báo cáo đang viết ngược.
3. **Lọc ở 24 bit rồi mới về 16 bit** (CT-09). Báo cáo đang viết ngược.
4. **Ghi tối đa 25 s**, báo cáo (Hình 3.15) đang ghi 15 s.
5. **Hệ số khử DC là 0,995**, không phải 0,95 (CT-07).
6. **Số 1 000 trong ví dụ lọc là đầu vào thử**, không phải tham số; tham số duy nhất là R hoặc α (CT-07, CT-08).
7. **dBFS trong code lấy mốc đỉnh 32 767**: sóng sin cực đại đọc −3 dBFS, khác quy ước AES17 (CT-11).
8. **Độ tin cậy Whisper** là trung bình cộng các `exp(avg_logprob)` của từng đoạn, mỗi giá trị là trung bình nhân xác suất token (CT-23).
9. **Âm lượng nhân rồi chia 256**, không phải dịch `>> 8` (CT-31).
10. **Kỳ trước của xu hướng không góp điểm**, chỉ đánh dấu "mới" (CT-33).

## E.3 Phân loại: chuẩn giáo trình hay đồ án tự đặt

| Chuẩn có tên, trích dẫn được | Đồ án tự chọn tham số / tự thiết kế |
|---|---|
| Nyquist, I²S, PCM/WAV, bù hai | 16 kHz, khung 256 mẫu, gói 1 024 B |
| DC blocker, lọc RC bậc 1 | R = 0,995; f_c = 80 Hz |
| RMS, dBFS, SNR | – |
| AGC attack/release, EMA, soft knee | 6 000; 0,5–4; 0,25/0,02; 250; T = 28 000 và đường cong H·e/(e+H) |
| VAD hai ngưỡng (Rabiner–Sambur), hangover | 3N, 700, 0,65, 3 khung, 700 ms, 250 ms |
| FIR cửa sổ Kaiser, nội suy tuyến tính | 129 hệ số, β = 8, 0,475 |
| Ratcliff/Obershelp (difflib) | 0,78; thưởng từ khoá |
| Whisper `avg_logprob` | cách đổi sang độ tin cậy |
| HMAC (RFC 2104), SHA-256, so sánh hằng số, Bearer (RFC 6750) | cửa sổ 30 s / 120 s |
| Hệ số Szymkiewicz–Simpson | ngưỡng 0,6; điểm xu hướng; 14 ngày; ≥ 2 bài/nguồn |

Câu trả lời mẫu khi bị hỏi "con số này lấy ở đâu": *"Công thức là dạng chuẩn [tên], em chỉ chọn tham số [giá trị] vì [lý do], và đã kiểm tra bằng [thay số/đo thật]."*

## E.4 Tài liệu tham khảo

1. A. V. Oppenheim, R. W. Schafer, *Discrete-Time Signal Processing*, 3rd ed., Pearson, 2010.
2. L. R. Rabiner, R. W. Schafer, *Theory and Applications of Digital Speech Processing*, Pearson, 2011.
3. R. G. Lyons, *Understanding Digital Signal Processing*, 3rd ed., Prentice Hall, 2010.
4. J. O. Smith III, *Introduction to Digital Filters with Audio Applications*, CCRMA, Stanford University (bản trực tuyến).
5. J. O. Smith III, *Digital Audio Resampling Home Page*, CCRMA, Stanford University (bản trực tuyến).
6. U. Zölzer (ed.), *DAFX: Digital Audio Effects*, 2nd ed., Wiley, 2011.
7. D. Giannoulis, M. Massberg, J. D. Reiss, "Digital Dynamic Range Compressor Design – A Tutorial and Analysis", *J. Audio Eng. Soc.*, vol. 60, no. 6, 2012.
8. L. R. Rabiner, M. R. Sambur, "An Algorithm for Determining the Endpoints of Isolated Utterances", *Bell System Technical Journal*, vol. 54, no. 2, 1975.
9. R. Martin, "Noise Power Spectral Density Estimation Based on Optimal Smoothing and Minimum Statistics", *IEEE Trans. Speech and Audio Processing*, vol. 9, no. 5, 2001.
10. J. F. Kaiser, "Nonrecursive Digital Filter Design Using the I0-sinh Window Function", *Proc. IEEE ISCAS*, 1974.
11. A. Radford và cs., "Robust Speech Recognition via Large-Scale Weak Supervision", OpenAI, 2022.
12. J. W. Ratcliff, D. E. Metzener, "Pattern Matching: The Gestalt Approach", *Dr. Dobb's Journal*, 1988.
13. AES17, *AES standard method for digital audio engineering – Measurement of digital audio equipment*, Audio Engineering Society.
14. Philips Semiconductors, *I²S bus specification*, 1986 (NXP UM11732); TDK InvenSense, *INMP441 datasheet*.
15. Microsoft/IBM, *Multimedia Programming Interface and Data Specifications 1.0* (RIFF WAVE), 1991.
16. H. Krawczyk, M. Bellare, R. Canetti, RFC 2104, 1997; NIST FIPS 198-1; NIST FIPS 180-4; M. Jones, D. Hardt, RFC 6750, 2012.
17. Google, *YouTube Data API v3 – Quota and compliance*, tài liệu trực tuyến.

> Lưu ý: tên tài liệu và tác giả ở trên là chính xác theo hiểu biết hiện có, nhưng **chưa đối chiếu số trang, số mục**. Trước khi đưa vào danh mục tham khảo của báo cáo, cần mở từng nguồn kiểm tra lại.

## E.5 Câu hỏi ôn tập (tự tính rồi đối chiếu)

1. Nếu fs = 22 050 Hz thì f_SCK bằng bao nhiêu? Một câu 5 s tốn bao nhiêu byte?
2. Khung 256 mẫu kéo dài bao lâu? 5 khung là bao nhiêu ms?
3. Khe I²S chứa `0xFFFF8000`. Sau hai lần dịch 8 bit được giá trị 16 bit nào?
4. Tính f_c của bộ khử DC nếu R = 0,99. Có ảnh hưởng giọng nói không?
5. Đầu vào không đổi D = 500 qua bộ khử DC. Viết y[0], y[1], y[2] và công thức y[n].
6. Tính α của bộ lọc thông cao nếu f_c = 100 Hz.
7. Tính dBFS của RMS 3 000. To hơn ngưỡng 700 bao nhiêu dB?
8. Người nói RMS 2 000, G hiện tại 1,0. Sau 1 khung và 2 khung, G bằng bao nhiêu?
9. Đầu vào giới hạn mềm là 45 000. Tính đầu ra.
10. Nền nhiễu 800, khung RMS 1 700 đến. N mới bằng bao nhiêu?
11. N = 800: tính T_nói, T_nhả. Người nói RMS 2 500 cần bao nhiêu ms để xác nhận bắt đầu?
12. Vì sao kết thúc nói cần cả 8 khung lẫn 700 ms? Điều kiện nào quyết định?
13. Câu hỏi 6 s: bao nhiêu byte, bao nhiêu khung xử lý, bao nhiêu khung gửi?
14. Gateway nhận gói 1 023 byte thì xử lý thế nào? Vì sao?
15. Whisper trả confidence 0,40. avg_logprob bằng bao nhiêu? So với mốc −1 thế nào?
16. Câu "giảm âm lượng đi" so với câu mẫu "giảm âm lượng": đi theo bậc nào của CT-24?
17. Câu trả lời Piper 4 s ở 22 050 Hz: sau khi đổi có bao nhiêu mẫu, WAV bao nhiêu byte?
18. Âm lượng 40 %: bao nhiêu dB, g_Q8 bao nhiêu? Mẫu 1 000 phát ra bằng bao nhiêu?
19. `millis()`: start = 4 294 900 000, now sau tràn = 30 000. Đã quá 90 s chưa?
20. Một món 5 bài, 2 bài có "gây sốt", từ 3 nguồn. Tính điểm. Nếu 5 bài từ 1 nguồn thì sao?
21. "bún bò huế" và "bún bò" có cùng món không? Tính bằng Jaccard thì được bao nhiêu?
22. Đơn: 3 cà phê sữa (0,05 L) + 1 trà sữa (0,2 L), tồn 0,3 L. Tính cần, thiếu, tồn sau.

<details>
<summary>Đáp án</summary>

1. 64 × 22 050 = 1 411 200 Hz; 22 050 × 2 × 5 = 220 500 B.
2. 16 ms; 80 ms.
3. `>> 8` → `0xFFFFFF80` (−128, 24 bit) → `>> 8` → `0xFFFFFFFF` (−1).
4. 0,01 × 16 000 / 2π ≈ 25,5 Hz; vẫn dưới 80 Hz nên giọng hầu như không bị ảnh hưởng, nhưng sát hơn.
5. y[0] = 500; y[1] = 0 + 0,995 × 500 = 497,5; y[2] = 0,995 × 497,5 ≈ 495,0; y[n] = 500 × 0,995ⁿ.
6. RC = 1/(2π·100) = 1,5915 ms; α = 1,5915 / (1,5915 + 0,0625) ≈ 0,9622.
7. 20·log10(3 000/32 767) ≈ −20,8 dBFS; 20·log10(3 000/700) ≈ 12,6 dB.
8. G_đích = 3; sau 1 khung 1 + 2 × 0,02 = 1,04; sau 2 khung 1,04 + 1,96 × 0,02 ≈ 1,079.
9. e = 17 000; 28 000 + 4 767 × 17 000 / 21 767 ≈ 31 723.
10. 1 700 > 2 × 800 = 1 600 → bị từ chối, giữ 800.
11. T_nói = 2 400, T_nhả = 1 560; RMS 2 500 ≥ 1 800 là tiếng mạnh → 2 khung = 32 ms.
12. Phải đúng cả hai; 700 ms (≈ 44 khung) dài hơn 128 ms nên thời gian im quyết định.
13. 192 000 B; 375 khung xử lý; ⌈192 000/1 024⌉ = 188 khung gửi (187,5 → gói cuối 512 B).
14. 1 023 mod 2 = 1 → từ chối "PCM16 binary frame must contain complete 16-bit samples", vì một mẫu 16 bit bị cắt đôi.
15. ln 0,40 ≈ −0,916; vẫn trên −1 nhưng rất sát.
16. Bậc 1: "đi" là từ đệm cuối câu bị bỏ, còn "giảm âm lượng" trùng nguyên văn → điểm 1,0 → VOLUME_DOWN.
17. 88 200 × 16 000/22 050 = 64 000 mẫu; 44 + 128 000 = 128 044 B.
18. (40 − 60) × 0,30 = −6 dB; 256 × 10^(−0,3) ≈ 128; 1 000 × 128 / 256 = 500.
19. (2³² − 4 294 900 000) + 30 000 = 97 296 ms ≥ 90 000 → đã quá.
20. 5 + 2 + 2 × 2 = 11; một nguồn → không đủ điều kiện (cần ≥ 2 nguồn).
21. K {bún, bò, huế} và {bún, bò}: overlap 2/2 = 1,0 → cùng món; Jaccard 2/3 ≈ 0,67.
22. Cần 0,05 × 3 + 0,2 = 0,35 L; thiếu 0,05 L; tồn về 0, có cảnh báo.

</details>
