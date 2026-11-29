# Các công thức và phép tính trong đồ án

> Chuyên đề bổ trợ cho chuỗi bài học Voice_Test. Gồm 9 nhóm (đã bỏ nhóm nguồn và pin).
> Mỗi mục: **công thức → ý nghĩa đại lượng → giá trị trong dự án → ví dụ tính tay → code thật → ghi nhớ**.
> Code trong repo viết rất dàn trải; các đoạn trích **gộp dòng cho gọn, giữ nguyên nội dung**, số dòng là số dòng thật.
> Đường dẫn: `Voice_Test/voice_assistant_edge_ai/...` viết tắt là `VT/`; `Smart_Kiosk_Backup/...` viết tắt là `SK/`.
> Ký hiệu: ★ bắt buộc nắm (có trong báo cáo hoặc dễ bị hỏi) · ☆ nên hiểu nguyên lý.

Mục lục
1. Âm thanh số và I²S
2. Đo mức tín hiệu
3. Bộ lọc và điều chỉnh độ lợi trên thiết bị
4. Phát hiện tiếng nói (VAD)
5. Lấy mẫu lại âm thanh trả lời (Piper)
6. Mạng, kích thước dữ liệu và thời gian
7. Bảo mật
8. Nghiệp vụ quán (kiosk và bếp)
9. Phân tích xu hướng món ăn
10. Bảng tra nhanh và câu hỏi ôn tập

---

## 1. Âm thanh số và I²S

### 1.1 ★ Tần số lấy mẫu và định lý Nyquist

**Công thức**

$$f_s \ge 2 f_{max}$$

- $f_s$: tần số lấy mẫu (số mẫu mỗi giây).
- $f_{max}$: tần số cao nhất của tín hiệu muốn giữ lại.
- $f_s/2$ gọi là **tần số Nyquist**: thành phần nào cao hơn sẽ bị "gập" xuống thành tạp âm (aliasing).

**Trong dự án:** $f_s = 16\,000$ Hz → giữ được tiếng nói tới **8 000 Hz**. Năng lượng chính của tiếng nói nằm dưới khoảng 4 kHz, phụ âm xát ("s", "x") tới khoảng 6–8 kHz, nên 16 kHz là mức chuẩn cho nhận dạng tiếng nói và cũng là đầu vào Whisper yêu cầu.

**Code** – `VT/src/config/audio_config.h:25`

```cpp
constexpr uint32_t SAMPLE_RATE_HZ = 16000;
constexpr uint16_t PCM_CHANNEL_COUNT = 1;
constexpr uint16_t PCM_BITS_PER_SAMPLE = 16;
constexpr size_t PCM_BYTES_PER_SAMPLE = PCM_BITS_PER_SAMPLE / 8;                         // 2
constexpr size_t PCM_BYTES_PER_SECOND = SAMPLE_RATE_HZ * PCM_CHANNEL_COUNT * PCM_BYTES_PER_SAMPLE;   // 32 000
```

### 1.2 ★ Tần số xung SCK của I²S – công thức (2.1), (2.2) trong báo cáo

**Công thức**

$$f_{SCK} = f_s \times N_{khe} \times N_{bit/khe} = 64 \times f_s \quad (2.1)$$

- $f_{SCK}$: tần số xung nhịp bit (BCLK).
- $N_{khe} = 2$: một khung I²S có khe trái và khe phải.
- $N_{bit/khe} = 32$: mỗi khe 32 chu kỳ xung.
- WS (chọn kênh) có tần số bằng $f_s$.

**Ví dụ tính**

$$f_{SCK} = 64 \times 16\,000 = 1\,024\,000 \text{ Hz} = 1{,}024 \text{ MHz} \quad (2.2)$$

**Code** – driver micro cấu hình đúng 32 bit × 2 khe:

```cpp
// VT/src/config/audio_config.h:67–103
constexpr uint16_t I2S_RAW_WORD_BITS = 32;          // mỗi khe 32 bit
constexpr size_t   I2S_SLOT_COUNT    = 2;           // trái + phải
constexpr size_t   I2S_FRAME_COUNT   = 256;         // số khung mỗi lần đọc
constexpr size_t   I2S_RAW_SAMPLE_COUNT = I2S_FRAME_COUNT * I2S_SLOT_COUNT;          // 512
constexpr size_t   I2S_RAW_BUFFER_BYTES = I2S_RAW_SAMPLE_COUNT * sizeof(int32_t);    // 2048 B

// VT/src/drivers/mic_driver.cpp:195–215
config.sample_rate          = AudioConfig::SAMPLE_RATE_HZ;          // 16000 → WS = 16 kHz
config.bits_per_sample      = I2S_BITS_PER_SAMPLE_32BIT;            // 32 bit mỗi khe
config.channel_format       = I2S_CHANNEL_FMT_RIGHT_LEFT;           // 2 khe
config.communication_format = I2S_COMM_FORMAT_STAND_I2S;
config.dma_buf_count        = AudioConfig::I2S_DMA_BUFFER_COUNT;    // 8
config.dma_buf_len          = AudioConfig::I2S_DMA_BUFFER_LENGTH;   // 256 khung
```

→ ESP32 tự sinh BCLK = 16 000 × 32 × 2 = 1,024 MHz, khớp công thức (2.2).

**Phép tính phụ:** bộ đệm DMA chứa 8 × 256 = 2 048 khung = 2 048 / 16 000 = **128 ms** âm thanh. Nếu vòng `loop()` bị chậm dưới 128 ms thì chưa mất mẫu.

### 1.3 ★ Dung lượng âm thanh

**Công thức**

$$B = f_s \times \frac{n_{bit}}{8} \times n_{kênh} \times t$$

- $B$: số byte; $n_{bit}$: số bit mỗi mẫu; $n_{kênh}$: số kênh; $t$: thời gian (giây).
- File WAV cộng thêm **44 byte** phần đầu.

**Giá trị và ví dụ**

| Trường hợp | Phép tính | Kết quả |
|---|---|---|
| 1 giây PCM16 mono 16 kHz | 16 000 × 2 × 1 × 1 | **32 000 B** |
| Câu hỏi 4 s | 32 000 × 4 | 128 000 B ≈ 125 KB |
| Ghi tối đa 25 s | 32 000 × 25 | **800 000 B** (cần PSRAM, SRAM chỉ khoảng 320 KB) |
| Câu trả lời 5 s (WAV) | 44 + 32 000 × 5 | 160 044 B ≈ 156 KB |
| Pre-roll 400 ms | 16 000 × 0,4 × 2 | 12 800 B |
| Bộ đệm vòng 1 s | 16 000 × 1 × 2 | 32 000 B |
| Giới hạn tải 2 MB đổi ra giây | (2 097 152 − 44) / 32 000 | ≈ **65,5 s** |

**Code** – `VT/src/config/audio_config.h:326–350`

```cpp
constexpr uint32_t PRE_ROLL_DURATION_MS  = 400;
constexpr size_t   PRE_ROLL_SAMPLE_COUNT = (SAMPLE_RATE_HZ * PRE_ROLL_DURATION_MS) / 1000;   // 6400
constexpr size_t   PRE_ROLL_BUFFER_BYTES = PRE_ROLL_SAMPLE_COUNT * sizeof(int16_t);          // 12 800
constexpr uint32_t RING_BUFFER_DURATION_MS  = 1000;
constexpr size_t   RING_BUFFER_SAMPLE_COUNT = (SAMPLE_RATE_HZ * RING_BUFFER_DURATION_MS) / 1000;   // 16 000
constexpr size_t   RING_BUFFER_BYTES = RING_BUFFER_SAMPLE_COUNT * sizeof(int16_t);                // 32 000
```

### 1.4 ★ Khung xử lý: đổi giữa số mẫu và thời gian

**Công thức**

$$T_{khung} = \frac{N_{mẫu}}{f_s}, \qquad \text{số khung/giây} = \frac{f_s}{N_{mẫu}}$$

**Trong dự án:** mỗi lần đọc I²S lấy **256 mẫu** → $T = 256/16\,000 = 16$ ms → **62,5 khung/s** (code làm tròn nguyên thành 62). Mọi phép tính RMS, VAD, AGC, nền nhiễu đều chạy **theo khung 16 ms** này.

**Code** – `VT/src/config/audio_config.h:134–157`

```cpp
constexpr uint32_t FRAME_DURATION_US = (I2S_FRAME_COUNT * 1000000ULL) / SAMPLE_RATE_HZ;   // 16 000 µs
constexpr float    FRAME_DURATION_MS = (I2S_FRAME_COUNT * 1000.0f) / SAMPLE_RATE_HZ;      // 16,0 ms
constexpr size_t   FRAMES_PER_SECOND = SAMPLE_RATE_HZ / I2S_FRAME_COUNT;                  // 62
```

Lưu ý phân biệt ba loại "khung":

| Loại | Kích thước | Dùng cho |
|---|---|---|
| Khung xử lý tín hiệu | 256 mẫu = 16 ms = 512 B | RMS, VAD, AGC (`FRAME_DURATION_US`) |
| Khung gửi WebSocket | 1 024 B = 512 mẫu = 32 ms | tải âm thanh lên (`WEBSOCKET_AUDIO_CHUNK_BYTES`) |
| `STREAM_FRAME_DURATION_MS = 20` | 320 mẫu = 640 B | hằng số khai báo trong `network_config.h:338`, **không phải** kích thước gửi thực tế |

### 1.5 ☆ Đổi mẫu 32 bit → 24 bit → 16 bit

**Công thức (dịch bit có dấu)**

$$x_{24} = x_{32} \gg 8, \qquad x_{16} = \text{clamp}(x_{24} \gg 8,\ -32768,\ 32767)$$

- INMP441 xuất mẫu **24 bit** đặt ở phần cao của khe 32 bit; dịch phải 8 bit lấy 24 bit có dấu.
- Sau khi lọc ở độ phân giải 24 bit, dịch thêm 8 bit để về 16 bit, rồi kẹp trong giới hạn PCM16.
- Dịch phải số âm trên ESP32-S3 giữ bit dấu (dịch số học).
- Dải động lý thuyết ≈ 6,02 × số bit: 24 bit ≈ 144 dB, 16 bit ≈ 96 dB – vẫn dư cho tiếng nói.

**Code**

```cpp
// VT/src/audio/audio_frontend.cpp:906 – 32 → 24 bit
int32_t AudioFrontend::convertRawWordToPcm24(int32_t rawWord) const {
    // ESP32-S3 dùng signed int32_t. Phép dịch phải trên target giữ bit dấu.
    return rawWord >> RAW_I2S_TO_PCM24_SHIFT;            // = 8
}

// VT/src/audio/audio_filters.cpp:2054 – 24 → 16 bit (sau khi lọc)
int32_t AudioFilterChain::convertFilteredPcm24ToPcm16(int32_t sample) const {
    int32_t converted = sample >> AudioConfig::PCM24_TO_PCM16_SHIFT;   // = 8
    if (converted > AudioConfig::PCM16_MAXIMUM_VALUE) converted = AudioConfig::PCM16_MAXIMUM_VALUE;
    if (converted < AudioConfig::PCM16_MINIMUM_VALUE) converted = AudioConfig::PCM16_MINIMUM_VALUE;
    ...
}
```

**Thứ tự chuỗi xử lý** (`audio_filters.cpp:2148–2252`): khử DC (24 bit) → lọc thông cao (24 bit) → đổi về 16 bit → AGC → giới hạn mềm.

**Ví dụ:** khe 32 bit = `0x12345600` → dịch 8 → `0x123456` (1 193 046, 24 bit) → dịch 8 → `0x1234` (4 660, 16 bit).

### Ghi nhớ nhóm 1
- $f_s = 16$ kHz giữ được tới 8 kHz; $f_{SCK} = 64 f_s = 1{,}024$ MHz.
- 32 000 B/s; 25 s = 800 KB nên phải dùng PSRAM.
- Khung xử lý 256 mẫu = 16 ms; khung gửi 1 024 B = 32 ms.
- 32 bit → 24 bit (dịch 8) → lọc → 16 bit (dịch 8, kẹp).

---

## 2. Đo mức tín hiệu

### 2.1 ★ RMS (căn bậc hai trung bình bình phương)

**Công thức**

$$\bar{x} = \frac{1}{N}\sum_{n=1}^{N} x[n], \qquad RMS = \sqrt{\frac{1}{N}\sum_{n=1}^{N} \left(x[n]-\bar{x}\right)^2}$$

- $x[n]$: giá trị mẫu; $N$: số mẫu trong khung (256).
- Code **trừ trung bình trước** (bỏ phần lệch một chiều còn sót) nên RMS phản ánh đúng phần dao động – chính là độ lệch chuẩn của khung.
- RMS là thước đo "độ to" dùng cho AGC, nền nhiễu và VAD.

**Ví dụ:** khung 4 mẫu [1000, −1000, 1000, −1000] → trung bình 0 → bình phương trung bình = 1 000 000 → RMS = **1 000**. Nếu cả khung lệch thêm +500 thành [1500, −500, 1500, −500], trung bình = 500, RMS **vẫn = 1 000** nhờ trừ trung bình.

**Code** – `VT/src/audio/audio_filters.cpp:936–1005` (AGC dùng cùng cách tính với `audio_quality.cpp:275–308`)

```cpp
float AutomaticGainControl::calculateRms(const PcmSample samples[], size_t sampleCount) const {
    if (samples == nullptr || sampleCount == 0) return 0.0f;
    long double sum = 0.0L;
    for (size_t index = 0; index < sampleCount; index++) sum += samples[index];
    const long double mean = sum / sampleCount;                         // trung bình
    long double squareSum = 0.0L;
    for (size_t index = 0; index < sampleCount; index++) {
        const long double centered = samples[index] - mean;             // trừ trung bình
        squareSum += centered * centered;
    }
    const long double meanSquare = squareSum / sampleCount;
    if (meanSquare <= 0.0L) return 0.0f;
    return static_cast<float>(sqrt(static_cast<double>(meanSquare)));
}
```

### 2.2 ★ dBFS (decibel so với mức tối đa)

**Công thức**

$$dBFS = 20 \log_{10}\!\left(\frac{RMS}{FS}\right), \qquad FS = 32\,767 \text{ (PCM16)}$$

- 0 dBFS là mức to nhất; càng âm càng nhỏ. Code kẹp trong [−120, 0].
- Hệ số **20** (không phải 10) vì đây là tỉ lệ **biên độ**; công suất tỉ lệ với bình phương biên độ.

**Bảng tính với các ngưỡng thật của dự án**

| RMS | Ý nghĩa trong dự án | dBFS |
|---|---|---|
| 6 000 | mục tiêu AGC | −14,7 |
| 1 800 | "tiếng nói mạnh" của VAD | −25,2 |
| 700 | ngưỡng nói tối thiểu của VAD | −33,4 |
| 250 | dưới mức này AGC không khuếch đại | −42,3 |
| 100 | nền nhiễu nhỏ nhất cho phép | −50,3 |

**Code** – `VT/src/audio/audio_quality.cpp:860–902`

```cpp
void AudioQualityAnalyzer::finalizeMetrics(AudioQualityMetrics &metrics, float fullScale, float noiseFloorRms) const {
    if (metrics.rms > 0.0f && fullScale > 0.0f) {
        metrics.dbfs = 20.0f * log10f(metrics.rms / fullScale);
        if (metrics.dbfs < -120.0f) metrics.dbfs = -120.0f;   // tránh nhỏ hơn giới hạn hiển thị
        if (metrics.dbfs > 0.0f)    metrics.dbfs = 0.0f;      // không vượt full scale
    } else {
        metrics.dbfs = -120.0f;
    }
    metrics.estimatedNoiseFloorRms = noiseFloorRms;
    metrics.signalToNoiseRatio = calculateSignalToNoiseRatio(metrics.rms, noiseFloorRms);
    ...
}
```

### 2.3 ☆ Tỉ số tín hiệu trên nhiễu (SNR)

**Công thức trong code (tỉ lệ, chưa đổi dB)**

$$SNR = \frac{RMS_{tín\ hiệu}}{RMS_{nền\ nhiễu}}, \qquad SNR_{dB} = 20\log_{10}(SNR)$$

**Ví dụ:** khung nói RMS 3 000, nền nhiễu 500 → SNR = 6 → 20·log₁₀6 ≈ **15,6 dB**.

**Code** – `VT/src/audio/audio_quality.cpp:1248–1266`

```cpp
float AudioQualityAnalyzer::calculateSignalToNoiseRatio(float signalRms, float noiseFloorRms) const {
    if (signalRms <= 0.0f) return 0.0f;
    if (noiseFloorRms <= 0.0f) return 0.0f;
    return signalRms / noiseFloorRms;
}
```

### 2.4 ☆ Phát hiện cắt đỉnh (clipping)

**Công thức**

$$r_{clip} = \frac{\#\{n : |x[n]| \ge 32\,000\}}{N}$$

- Ngưỡng 32 000 (gần 32 767); có **từ 3 mẫu** trở lên thì gắn cờ cắt đỉnh (`CLIPPING_SAMPLE_LIMIT = 3`).
- Khung bị cắt đỉnh **không được dùng** để cập nhật nền nhiễu, và VAD không bắt đầu nói từ khung có tỉ lệ cắt đỉnh quá cao.

**Ví dụ:** khung 256 mẫu có 5 mẫu ≥ 32 000 → $r = 5/256 ≈ 1{,}95\%$, có cờ cắt đỉnh.

**Code** – `VT/src/audio/audio_quality.cpp:279–319`

```cpp
const int64_t rawMagnitude = absoluteValue(sample);
if (rawMagnitude >= AudioConfig::PCM16_CLIPPING_THRESHOLD) metrics.clippingSampleCount++;   // 32 000
...
metrics.clippingRatio = static_cast<float>(metrics.clippingSampleCount / static_cast<double>(sampleCount));
```

### Ghi nhớ nhóm 2
- RMS trừ trung bình rồi mới bình phương; tính theo khung 256 mẫu.
- dBFS = 20·log₁₀(RMS/32 767); ngưỡng 700 ≈ −33 dBFS, mục tiêu AGC 6 000 ≈ −15 dBFS.
- SNR trong code là tỉ lệ thường; đổi dB phải nhân 20·log₁₀.
- Cắt đỉnh: |x| ≥ 32 000, từ 3 mẫu thì gắn cờ.

---

## 3. Bộ lọc và điều chỉnh độ lợi trên thiết bị

### 3.1 ★ Khử thành phần một chiều (DC blocker)

**Công thức (bộ lọc IIR bậc 1)**

$$y[n] = x[n] - x[n-1] + \alpha\, y[n-1], \qquad f_c \approx \frac{(1-\alpha)\, f_s}{2\pi}$$

- $x[n] - x[n-1]$: lấy **hiệu** hai mẫu liên tiếp, nên phần không đổi (DC) bị triệt tiêu.
- $\alpha\, y[n-1]$: hồi tiếp để tín hiệu xoay chiều đi qua gần như nguyên vẹn.
- $\alpha$ càng gần 1, tần số cắt càng thấp.

**Ví dụ tính:** $\alpha = 0{,}995$, $f_s = 16\,000$ → $f_c ≈ 0{,}005 × 16\,000 / 6{,}283 ≈$ **12,7 Hz**. Tiếng nói (≥ 80 Hz) gần như không bị ảnh hưởng.

**Kiểm tra bằng tín hiệu DC:** cho x = 1 000 liên tục, y[0] = 1000 − 0 + 0 = 1 000; y[1] = 1000 − 1000 + 0,995·1000 = 995; y[2] = 990,0… → giảm dần về 0 theo hệ số 0,995 mỗi mẫu. Sau 1 000 mẫu (62,5 ms), còn 1 000 × 0,995¹⁰⁰⁰ ≈ 6,7.

**Code** – `VT/src/config/audio_config.h:186`, `VT/src/audio/audio_filters.cpp:210–247`

```cpp
constexpr float DC_BLOCKER_COEFFICIENT = 0.995f;

int32_t DcBlocker::processSample(int32_t inputSample) {
    if (!initialized_ || !enabled_) return inputSample;
    const long double outputSample = static_cast<long double>(inputSample)
                                   - static_cast<long double>(previousInputSample_)
                                   + static_cast<long double>(coefficient_) * static_cast<long double>(previousOutputSample_);
    previousInputSample_ = inputSample;
    const int32_t clampedOutput = clampToInt32(outputSample);
    previousOutputSample_ = static_cast<float>(clampedOutput);
    return clampedOutput;
}
```

### 3.2 ☆ Lọc thông cao RC bậc 1 (80 Hz)

**Công thức**

$$RC = \frac{1}{2\pi f_c}, \quad \Delta t = \frac{1}{f_s}, \quad \alpha = \frac{RC}{RC + \Delta t}, \quad y[n] = \alpha\,\big(y[n-1] + x[n] - x[n-1]\big)$$

- Đây là dạng số của mạch RC lọc thông cao.
- Khác DC blocker: hệ số $\alpha$ **tính từ tần số cắt** chứ không cho sẵn.

**Ví dụ tính:** $f_c = 80$ Hz → $RC = 1/(2π·80) ≈ 1{,}989$ ms; $Δt = 62{,}5$ µs → $α = 1{,}989/(1{,}989 + 0{,}0625) ≈$ **0,9695**. Tiếng ù quạt hút, tủ lạnh (50–60 Hz) bị giảm, giọng nói (≥ 100 Hz) đi qua.

**Code** – `VT/src/audio/audio_filters.cpp:553–631`, `audio_config.h:199`

```cpp
constexpr float HIGH_PASS_CUTOFF_HZ = 80.0f;

bool HighPassFilter::calculateCoefficient() {
    if (cutoffFrequencyHz_ <= 0.0f || sampleRateHz_ == 0) return false;
    constexpr float TWO_PI_VALUE = 6.28318530717958647692f;
    const float sampleIntervalSeconds = 1.0f / static_cast<float>(sampleRateHz_);       // Δt
    const float rcSeconds = 1.0f / (TWO_PI_VALUE * cutoffFrequencyHz_);                 // RC
    alpha_ = rcSeconds / (rcSeconds + sampleIntervalSeconds);                           // α
    return alpha_ > 0.0f && alpha_ < 1.0f;
}

int32_t HighPassFilter::processSample(int32_t inputSample) {
    if (!initialized_ || !enabled_) return inputSample;
    const long double outputSample = alpha_ * (previousOutputSample_ + inputSample - previousInputSample_);
    previousInputSample_ = inputSample;
    const int32_t clampedOutput = clampToInt32(outputSample);
    previousOutputSample_ = static_cast<float>(clampedOutput);
    return clampedOutput;
}
```

### 3.3 ★ Tự động điều chỉnh độ lợi (AGC)

**Công thức**

$$G_{đích} = \text{clamp}\!\left(\frac{RMS_{mục\ tiêu}}{RMS_{khung}},\ G_{min},\ G_{max}\right) \quad (\text{nếu } RMS_{khung} \le 250 \text{ thì } G_{đích} = 1)$$

$$G \leftarrow G + (G_{đích} - G)\cdot k, \qquad k = \begin{cases} 0{,}25 & G_{đích} < G \ (\text{cần giảm – "attack"}) \\ 0{,}02 & G_{đích} \ge G \ (\text{cần tăng – "release"}) \end{cases}$$

$$y[n] = \text{clamp}\big(\text{round}(x[n]\cdot G),\ -32768,\ 32767\big)$$

**Giá trị:** mục tiêu 6 000; $G \in [0{,}5;\ 4{,}0]$; cổng nhiễu 250 (`audio_config.h:209–224`).

**Ý nghĩa của hệ số làm mượt $k$.** Mỗi khung, $G$ đi thêm một phần $k$ quãng đường còn lại tới đích. Số khung để đi được 63% quãng đường ≈ $-1/\ln(1-k)$:
- giảm, k = 0,25: ≈ 3,5 khung ≈ **56 ms** → phản ứng nhanh khi có tiếng to đột ngột (tránh vỡ tiếng);
- tăng, k = 0,02: ≈ 49,5 khung ≈ **0,8 s** → tăng từ từ, không khuếch đại nhầm tiếng ồn ngắn.

**Ví dụ tính**
- Người nói nhỏ, RMS 1 500: $G_{đích} = 6000/1500 = 4{,}0$. Đang $G = 1$ → khung sau $G = 1 + 3 × 0{,}02 = 1{,}06$; khung tiếp $1{,}06 + 2{,}94 × 0{,}02 ≈ 1{,}119$…
- Tiếng hét, RMS 12 000: $G_{đích} = 0{,}5$. Đang $G = 1$ → khung sau $G = 1 − 0{,}5 × 0{,}25 = 0{,}875$.
- Bếp im, RMS 200 (≤ 250): $G_{đích} = 1$, không khuếch đại tiếng ồn nền.

**Code** – `VT/src/audio/audio_filters.cpp:1011–1137`

```cpp
float AutomaticGainControl::calculateTargetGain(float frameRms) const {
    if (frameRms <= AudioConfig::AGC_NOISE_GATE_RMS) {
        // Khi tín hiệu gần noise floor, không nâng gain. Gain hiện tại vẫn được đưa từ từ về 1.0.
        return 1.0f;
    }
    float targetGain = targetRms_ / frameRms;
    if (targetGain < minimumGain_) targetGain = minimumGain_;
    if (targetGain > maximumGain_) targetGain = maximumGain_;
    return targetGain;
}

float AutomaticGainControl::updateGain(float targetGain) {
    // Cần giảm gain: dùng attack rate lớn hơn để phản ứng nhanh với tín hiệu đột ngột quá lớn.
    const float rate = targetGain < currentGain_ ? AudioConfig::AGC_ATTACK_RATE      // 0.25
                                                 : AudioConfig::AGC_RELEASE_RATE;    // 0.02
    currentGain_ += (targetGain - currentGain_) * rate;
    if (currentGain_ < minimumGain_) currentGain_ = minimumGain_;
    if (currentGain_ > maximumGain_) currentGain_ = maximumGain_;
    return currentGain_;
}

PcmSample AutomaticGainControl::applyGain(PcmSample inputSample, float gain, uint32_t &clippedSampleCount) const {
    const long double scaledSample = static_cast<long double>(inputSample) * gain;
    if (scaledSample > AudioConfig::PCM16_MAXIMUM_VALUE) { clippedSampleCount++; return AudioConfig::PCM16_MAXIMUM_VALUE; }
    if (scaledSample < AudioConfig::PCM16_MINIMUM_VALUE) { clippedSampleCount++; return AudioConfig::PCM16_MINIMUM_VALUE; }
    return static_cast<PcmSample>(lround(static_cast<double>(scaledSample)));
}
```

### 3.4 ★ Giới hạn mềm (soft limiter)

**Công thức** (với $|x| > T$; dấu giữ nguyên)

$$H = 32\,767 - T, \qquad e = |x| - T, \qquad |y| = T + \frac{H \cdot e}{e + H}$$

- $T = 28\,000$: dưới ngưỡng thì giữ nguyên.
- $H = 4\,767$: khoảng "đệm" còn lại tới mức tối đa.
- Hàm $\frac{H e}{e+H}$ tăng dần nhưng **không bao giờ vượt $H$**, nên $|y| < 32\,767$: nén mềm thay vì cắt cụt (đỡ rè).

**Ví dụ tính**

| Đầu vào | e | Đầu ra |
|---|---|---|
| 20 000 | – (dưới ngưỡng) | 20 000 |
| 30 000 | 2 000 | 28 000 + 4 767·2 000 / 6 767 ≈ **29 409** |
| 34 000 | 6 000 | 28 000 + 4 767·6 000 / 10 767 ≈ **30 656** |
| 60 000 | 32 000 | 28 000 + 4 767·32 000 / 36 767 ≈ **32 149** |

**Code** – `VT/src/audio/audio_filters.cpp:1477–1598`, `audio_config.h:234`

```cpp
constexpr int16_t SOFT_LIMITER_THRESHOLD = 28000;

PcmSample SoftLimiter::processSample(int32_t inputSample, bool &limited) const {
    limited = false;
    if (!initialized_ || !enabled_) return clampToPcm16(inputSample);
    int32_t magnitude = inputSample;  int32_t sign = 1;
    if (magnitude < 0) { sign = -1; magnitude = (magnitude == INT32_MIN) ? INT32_MAX : -magnitude; }
    if (magnitude <= threshold_) return clampToPcm16(inputSample);       // dưới ngưỡng: giữ nguyên
    limited = true;
    const float threshold = static_cast<float>(threshold_);
    const float headroom  = static_cast<float>(AudioConfig::PCM16_MAXIMUM_VALUE - threshold_);   // H
    const float excess    = static_cast<float>(magnitude - threshold_);                         // e
    // Nén mềm bằng đường cong bão hòa: compressedExcess = headroom × excess / (excess + headroom)
    float compressedExcess = 0.0f;
    if (headroom > 0.0f) compressedExcess = headroom * excess / (excess + headroom);
    float outputMagnitude = threshold + compressedExcess;
    if (outputMagnitude > AudioConfig::PCM16_MAXIMUM_VALUE) outputMagnitude = AudioConfig::PCM16_MAXIMUM_VALUE;
    const int32_t outputSample = static_cast<int32_t>(lroundf(outputMagnitude)) * sign;
    return clampToPcm16(outputSample);
}
```

### 3.5 ★ Đổi dB và hệ số khuếch đại – âm lượng loa (số nguyên Q8)

**Công thức**

$$k = 10^{dB/20}, \qquad g_{Q8} = \text{round}(256 \cdot k)$$

$$dB(v) = \begin{cases} (v - 60)\times 0{,}15 & v \ge 60\% \\ (v - 60)\times 0{,}30 & v < 60\% \end{cases}$$

- **Q8**: số thực lưu dưới dạng số nguyên nhân 256 (256 = ×1,0), để nhân trên vi điều khiển nhanh và không cần số thực: $y = (x \cdot g_{Q8}) \gg 8$.
- 60% là mức gốc (0 dB). Trên 60% mỗi 10% thêm 1,5 dB (tối đa +6 dB); dưới 60% mỗi 10% bớt 3 dB.
- +6 dB ≈ gấp đôi biên độ; −6 dB ≈ một nửa.

**Bảng tính**

| Âm lượng | dB | k | g_Q8 |
|---|---|---|---|
| 10% | −15 | 0,178 | 46 |
| 30% | −9 | 0,355 | 91 |
| 60% | 0 | 1,000 | 256 |
| 80% | +3 | 1,413 | 362 |
| 100% | +6 | 1,995 | 511 |

**Code** – `VT/src/audio/audio_player.cpp:1369–1390`

```cpp
int32_t AudioPlayer::gainQ8ForVolume(int32_t volumePercent) {
    if (volumePercent <= 0) return 0;
    if (volumePercent > 100) volumePercent = 100;
    // Trên 60%: mỗi 10% thêm 1,5 dB (tối đa +6 dB, soft limiter chống rè).
    // Dưới 60%: mỗi 10% bớt 3 dB để nghe rõ sự khác biệt.
    const float decibel = volumePercent >= 60 ? (volumePercent - 60) * 0.15f
                                              : (volumePercent - 60) * 0.30f;
    return static_cast<int32_t>(lroundf(256.0f * powf(10.0f, decibel / 20.0f)));
}
```

Khi phát, khối âm thanh được nhân hệ số này rồi qua giới hạn mềm (`audio_player.cpp:677–714`).

### Ghi nhớ nhóm 3
- DC blocker α = 0,995 → f_c ≈ 12,7 Hz; HPF RC 80 Hz → α ≈ 0,9695.
- AGC: G_đích = 6000/RMS, kẹp [0,5; 4]; giảm nhanh (0,25 ≈ 56 ms), tăng chậm (0,02 ≈ 0,8 s); dưới 250 không khuếch đại.
- Soft limiter: |y| = T + H·e/(e+H), T = 28 000, không bao giờ vượt 32 767.
- k = 10^(dB/20); Q8: 256 = ×1; âm lượng 60% = 0 dB, 100% = +6 dB.

---

## 4. Phát hiện tiếng nói (VAD)

### 4.1 ★ Nền nhiễu: hiệu chuẩn rồi cập nhật dần (EMA bất đối xứng)

**Giai đoạn hiệu chuẩn** (50 khung đầu ≈ 0,8 s): trung bình cộng

$$N = \frac{1}{m}\sum_{i=1}^{m} RMS_i \qquad (m \le 50)$$

**Giai đoạn theo dõi**: trung bình trượt hàm mũ (EMA)

$$N \leftarrow \alpha N + (1-\alpha)\, RMS, \qquad \alpha = \begin{cases} 0{,}85 & RMS < N \ (\text{yên hơn: giảm nhanh}) \\ 0{,}995 & RMS > N \ (\text{ồn hơn: tăng chậm}) \\ 0{,}95 & RMS = N \end{cases}$$

Kẹp $N \in [100;\ 20\,000]$.

**Khung bị từ chối, không dùng để cập nhật:** đang có tiếng nói; bị cắt đỉnh; lúc hiệu chuẩn mà RMS > 4 × 1 000; lúc theo dõi mà RMS > **2 × N** (có thể là tiếng nói hoặc tiếng va chạm); chất lượng quá thấp.

**Hằng số thời gian** (số khung để đi 63% quãng đường ≈ $-1/\ln\alpha$):
- giảm (0,85): ≈ 6,2 khung ≈ **0,1 s** → bếp vừa tắt máy là ngưỡng hạ ngay;
- tăng (0,995): ≈ 200 khung ≈ **3,2 s** → một tiếng xoong rơi không làm ngưỡng nhảy vọt.

**Ví dụ tính** (N = 1 000)
- Khung RMS 400 → N = 0,85·1000 + 0,15·400 = **910**.
- Khung RMS 1 500 (< 2 000) → N = 0,995·1000 + 0,005·1500 = **1 002,5**.
- Khung RMS 2 500 (> 2 × 1000) → **bị từ chối**, N giữ 1 000.

**Code** – `VT/src/audio/noise_estimator.cpp:383–575`, hằng số ở `noise_estimator.h:720–770`

```cpp
constexpr float NOISE_TRACKING_ALPHA = AudioConfig::NOISE_ESTIMATOR_ALPHA;   // 0.95
constexpr float LOWER_NOISE_ALPHA  = 0.85f;
constexpr float HIGHER_NOISE_ALPHA = 0.995f;
constexpr float MAXIMUM_NOISE_UPDATE_RATIO = 2.0f;
constexpr float CALIBRATION_MAXIMUM_RMS_MULTIPLIER = 4.0f;

// Lọc khung (rút gọn)
if (clippingDetected) return NoiseUpdateStatus::REJECTED_CLIPPING;
if (speechActive)     return NoiseUpdateStatus::REJECTED_SPEECH;
if (state_ == NoiseEstimatorState::CALIBRATING &&
    frameRms > AudioConfig::INITIAL_NOISE_FLOOR_RMS * CALIBRATION_MAXIMUM_RMS_MULTIPLIER) return NoiseUpdateStatus::REJECTED_SPEECH;
if (state_ == NoiseEstimatorState::TRACKING && noiseFloorRms_ > 0.0f &&
    frameRms > noiseFloorRms_ * MAXIMUM_NOISE_UPDATE_RATIO) return NoiseUpdateStatus::REJECTED_SPEECH;

// Hiệu chuẩn: trung bình cộng – noise_estimator.cpp:454
calibrationRmsSum_ += frameRms;
calibrationFrameCount_++;
appliedAlpha = (calibrationFrameCount_ - 1) / (float) calibrationFrameCount_;
const float calibratedNoiseFloor = calibrationRmsSum_ / calibrationFrameCount_;
if (calibrationFrameCount_ >= AudioConfig::NOISE_CALIBRATION_FRAME_COUNT) state_ = NoiseEstimatorState::TRACKING;   // 50

// Theo dõi: EMA bất đối xứng – noise_estimator.cpp:517
float alpha = NOISE_TRACKING_ALPHA;
if (frameRms < noiseFloorRms_)      alpha = LOWER_NOISE_ALPHA;    // môi trường yên hơn: giảm tương đối nhanh
else if (frameRms > noiseFloorRms_) alpha = HIGHER_NOISE_ALPHA;   // ồn hơn: tăng chậm để tránh học nhầm transient
const float updatedNoiseFloor = alpha * noiseFloorRms_ + (1.0f - alpha) * frameRms;
return clampNoiseFloor(updatedNoiseFloor);                         // [100; 20 000]
```

### 4.2 ★ Ngưỡng bắt đầu nói và ngưỡng nhả (hysteresis theo mức)

**Công thức**

$$T_{nói} = \max\big(3 \cdot N_{hiệu\ dụng},\ 700\big), \qquad T_{nhả} = \max\big(0{,}65 \cdot T_{nói},\ 0{,}65 \cdot 700\big)$$

- $N_{hiệu\ dụng} = N$; nhưng khi độ tin cậy của bộ ước lượng còn < 0,5 (mới khởi động) thì dùng giá trị ban đầu 1 000 → ngưỡng tạm là 3 000.
- Hai ngưỡng khác nhau (**hysteresis**): phải to hơn $T_{nói}$ mới tính là bắt đầu nói, nhưng chỉ cần nhỏ hơn $T_{nhả}$ (thấp hơn) mới tính là im. Tránh bật/tắt liên tục khi giọng dao động quanh ngưỡng.

**Ví dụ tính**

| Nền nhiễu N | 3N | T_nói | T_nhả |
|---|---|---|---|
| 150 (phòng yên) | 450 | **700** (sàn tối thiểu) | 455 |
| 500 (bếp bình thường) | 1 500 | **1 500** | 975 |
| 1 200 (bếp ồn) | 3 600 | **3 600** | 2 340 |

**Độ tin cậy năng lượng** (dùng trong kết quả VAD):

$$c_{năng\ lượng} = \text{clamp}\!\left(0{,}5 \cdot \frac{RMS}{T_{nói}},\ 0,\ 1\right)$$

RMS bằng ngưỡng → 0,5; gấp đôi ngưỡng → 1,0.

**Code**

```cpp
// VT/src/config/audio_config.h:291–297
constexpr float VAD_SPEECH_THRESHOLD_MULTIPLIER = 3.0f;
constexpr float VAD_ABSOLUTE_MINIMUM_RMS = 700.0f;
constexpr float VAD_STRONG_SPEECH_RMS = 1800.0f;

// VT/src/audio/noise_estimator.cpp:686–725
float NoiseEstimator::getDynamicSpeechThresholdRms(float multiplier) const {
    if (!isfinite(multiplier) || multiplier <= 0.0f) return AudioConfig::VAD_ABSOLUTE_MINIMUM_RMS;
    // Khi confidence còn thấp, dùng initial noise floor để tránh threshold dao động quá sớm trong calibration.
    float effectiveNoiseFloor = noiseFloorRms_;
    if (getConfidence() < MINIMUM_DYNAMIC_THRESHOLD_CONFIDENCE) effectiveNoiseFloor = AudioConfig::INITIAL_NOISE_FLOOR_RMS;  // 0.5 → 1000
    float threshold = effectiveNoiseFloor * multiplier;
    if (threshold < AudioConfig::VAD_ABSOLUTE_MINIMUM_RMS) threshold = AudioConfig::VAD_ABSOLUTE_MINIMUM_RMS;
    ...
}

// VT/src/audio/voice_activity_detector.cpp:727–750
float VoiceActivityDetector::calculateReleaseThresholdRms(float speechThresholdRms) const {
    float releaseThresholdRms = speechThresholdRms * VAD_RELEASE_THRESHOLD_RATIO;            // 0.65
    // Release threshold không được nhỏ đến mức mọi noise frame đều duy trì speech.
    const float minimumReleaseThreshold = AudioConfig::VAD_ABSOLUTE_MINIMUM_RMS * VAD_RELEASE_THRESHOLD_RATIO;   // 455
    if (releaseThresholdRms < minimumReleaseThreshold) releaseThresholdRms = minimumReleaseThreshold;
    return releaseThresholdRms;
}

// VT/src/audio/voice_activity_detector.cpp:759–783
float energyConfidence = input.rms / speechThresholdRms;
// RMS bằng threshold tương ứng confidence năng lượng 0.5. RMS gấp đôi threshold tương ứng 1.0.
energyConfidence *= 0.5f;
energyConfidence = clampUnit(energyConfidence);
```

### 4.3 ★ Hysteresis theo thời gian: xác nhận bắt đầu và kết thúc nói

**Quy tắc** (mỗi khung 16 ms)

| Sự kiện | Điều kiện | Quy ra thời gian |
|---|---|---|
| Bắt đầu nói | 3 khung liên tiếp RMS ≥ T_nói (chất lượng đạt, không cắt đỉnh quá mức) | 3 × 16 = **48 ms** |
| Bắt đầu nói (tiếng mạnh, RMS ≥ 1 800) | chỉ cần 2 khung | **32 ms** |
| Kết thúc nói | **đồng thời** ≥ 8 khung liên tiếp dưới T_nhả **và** im lặng ≥ 700 ms | max(128 ms, 700 ms) = **700 ms** |
| Bỏ qua (quá ngắn) | đoạn nói < 250 ms | quay lại chờ |
| Tối đa một câu | 25 000 ms | tự dừng |
| Giữ trước (pre-roll) | 400 ms trước thời điểm xác nhận | không mất âm đầu câu |

**Ước lượng lại thời điểm bắt đầu nói** (vì phải chờ đủ khung mới xác nhận):

$$t_{bắt\ đầu} = t_{xác\ nhận} - (k-1)\cdot T_{khung}$$

với $k$ là số khung đã đếm. Ví dụ $k = 3$ → lùi lại 2 × 16 = 32 ms.

**Code** – `VT/src/audio/voice_activity_detector.cpp`

```cpp
// 678: khung có phải "ứng viên tiếng nói"?
bool VoiceActivityDetector::isSpeechCandidate(const VadFrameInput &input, float speechThresholdRms) const {
    if (!input.frameValid) return false;
    if (input.qualityScore < VAD_MINIMUM_START_QUALITY_SCORE) return false;
    if (input.clippingRatio > VAD_MAXIMUM_START_CLIPPING_RATIO) return false;
    return input.rms >= speechThresholdRms;
}
// 710: tiếng mạnh
bool VoiceActivityDetector::isStrongSpeech(const VadFrameInput &input) const {
    return input.frameValid && input.qualityScore >= VAD_MINIMUM_START_QUALITY_SCORE &&
           input.clippingRatio <= VAD_MAXIMUM_START_CLIPPING_RATIO && input.rms >= AudioConfig::VAD_STRONG_SPEECH_RMS;
}

// 891–946: đếm khung để xác nhận bắt đầu
if (!isSpeechCandidate(input, speechThresholdRms)) {
    consecutiveSpeechFrameCount_ = 0;
    consecutiveSilenceFrameCount_++;
    state_ = VadState::WAITING_FOR_SPEECH;
    statistics_.falseStartCount++;                   // khởi đầu giả
    return VadEvent::SILENCE;
}
consecutiveSpeechFrameCount_++;
consecutiveSilenceFrameCount_ = 0;
const size_t requiredAttackFrames = isStrongSpeech(input) ? VAD_STRONG_SPEECH_ATTACK_FRAME_COUNT   // 2
                                                          : AudioConfig::VAD_ATTACK_FRAME_COUNT;  // 3
if (consecutiveSpeechFrameCount_ >= requiredAttackFrames) {
    confirmSpeechStart(currentTimeMs);
    return VadEvent::SPEECH_START;
}

// 978: lùi thời điểm bắt đầu
const uint64_t attackDurationMs64 =
    ((consecutiveSpeechFrameCount_ > 0 ? consecutiveSpeechFrameCount_ - 1 : 0) * AudioConfig::FRAME_DURATION_US) / 1000ULL;

// 1120–1150: kết thúc nói cần CẢ HAI điều kiện
consecutiveSilenceFrameCount_++;
const uint32_t trailingSilenceDurationMs = currentTimeMs - trailingSilenceStartedAtMs_;
const bool enoughReleaseFrames = consecutiveSilenceFrameCount_ >= AudioConfig::VAD_RELEASE_FRAME_COUNT;   // 8
const bool enoughSilenceTime   = trailingSilenceDurationMs >= AudioConfig::VAD_SPEECH_END_SILENCE_MS;     // 700
if (enoughReleaseFrames && enoughSilenceTime) return confirmSpeechEnd(currentTimeMs, reason);

// 1161–1197: quá ngắn thì bỏ
const uint32_t speechDurationMs = getCurrentSpeechDurationMs(currentTimeMs);
if (speechDurationMs < AudioConfig::VAD_MINIMUM_SPEECH_MS) {                    // 250
    state_ = VadState::WAITING_FOR_SPEECH;
    reason = VadDecisionReason::MINIMUM_DURATION_NOT_REACHED;
    return VadEvent::SPEECH_TOO_SHORT;
}
state_ = VadState::SPEECH_COMPLETE;
```

Các trạng thái VAD (`voice_activity_detector.h:18`): IDLE → WAITING_FOR_SPEECH → POSSIBLE_SPEECH → SPEECH_ACTIVE → POSSIBLE_SPEECH_END → SPEECH_COMPLETE (cùng WAIT_TIMEOUT, UTTERANCE_TIMEOUT, FROZEN).

**Ví dụ một câu nói** (bếp bình thường, N = 500 → T_nói 1 500, T_nhả 975)

```
khung:  …  1   2   3   4 … 120 121 … 164 …
RMS:    400 1700 1600 1900 … 2200 900 … 800
        im  ứng viên ×3 → BẮT ĐẦU NÓI (lùi 32 ms)          dưới 975 liên tục
                                                ≥ 8 khung VÀ ≥ 700 ms (44 khung) → KẾT THÚC
```

Riêng ở chế độ **bấm-một-lần**, bộ ghi đặt `setManualStop(true)` nên **không** tự dừng khi im lặng, chỉ dừng khi bấm lần hai hoặc đủ 25 s (Bài 1, mục 1.2).

### Ghi nhớ nhóm 4
- Nền nhiễu: hiệu chuẩn bằng trung bình 50 khung; sau đó EMA giảm nhanh (0,85) tăng chậm (0,995); bỏ khung > 2N.
- T_nói = max(3N, 700); T_nhả = 0,65 × T_nói.
- Bắt đầu: 3 khung (48 ms), tiếng mạnh 2 khung; kết thúc: 8 khung và 700 ms im; < 250 ms bỏ; pre-roll 400 ms.

---

## 5. Lấy mẫu lại âm thanh trả lời (Piper)

### 5.1 ☆ Số mẫu sau khi đổi tần số

**Công thức**

$$N_{đích} = \text{round}\!\left(N_{nguồn}\cdot\frac{f_{đích}}{f_{nguồn}}\right)$$

**Trong dự án:** mô hình Piper `vi_VN-vais1000-medium` sinh ở **22 050 Hz**, thiết bị cần **16 000 Hz**.

**Ví dụ:** câu trả lời 3 s → 66 150 mẫu nguồn → round(66 150 × 16 000 / 22 050) = **48 000** mẫu → WAV = 44 + 96 000 = 96 044 B.

### 5.2 ☆ Lọc thông thấp trước khi hạ tần số (FIR sinc – cửa sổ Kaiser)

**Vì sao:** hạ về 16 kHz thì Nyquist mới là 8 kHz; các thành phần 8–11 kHz của âm 22 050 Hz sẽ bị gập xuống thành tạp âm nếu không lọc trước.

**Công thức**

$$f_c^{chuẩn\ hóa} = \frac{0{,}475 \cdot f_{đích}}{f_{nguồn}}, \qquad h[k] = 2 f_c \,\text{sinc}\big(2 f_c (k - \tfrac{M-1}{2})\big)\cdot w_{Kaiser}[k], \qquad h \leftarrow \frac{h}{\sum h}$$

- $M = 129$ hệ số (số lẻ → pha tuyến tính, độ trễ đối xứng).
- $\beta = 8$ cho cửa sổ Kaiser (dải chặn suy giảm mạnh).
- Chia cho tổng để độ lợi ở 0 Hz bằng 1 (âm lượng không đổi).
- Sau lọc, dùng **nội suy tuyến tính** để lấy giá trị ở các vị trí mẫu mới.

**Ví dụ tính:** $f_c = 0{,}475 × 16\,000 / 22\,050 ≈ 0{,}3447$ (theo chu kỳ/mẫu nguồn) → $0{,}3447 × 22\,050 =$ **7 600 Hz**, thấp hơn Nyquist đích 8 000 Hz một khoảng an toàn.

**Code** – `VT/gateway/src/voice_gateway/tts/piper_service.py`

```python
# dòng 64–66
RESAMPLE_FILTER_TAPS: Final[int] = 129
RESAMPLE_FILTER_CUTOFF_RATIO: Final[float] = 0.475  # so với tần số lấy mẫu ĐÍCH: 7600 Hz khi đích là 16 kHz
RESAMPLE_FILTER_KAISER_BETA: Final[float] = 8.0

# dòng 113
def _lowpass_before_downsampling(signal, *, source_sample_rate_hz, target_sample_rate_hz):
    """FIR cửa sổ Kaiser, pha tuyến tính, không trễ. Thành phần trên Nyquist đích nếu không bị lọc
    sẽ bị gập thành tạp âm trong dải nghe được."""
    taps = RESAMPLE_FILTER_TAPS
    if signal.size < taps * 2:
        return signal
    cutoff = RESAMPLE_FILTER_CUTOFF_RATIO * target_sample_rate_hz / source_sample_rate_hz
    offsets = np.arange(taps, dtype=np.float64) - (taps - 1) / 2.0
    kernel = 2.0 * cutoff * np.sinc(2.0 * cutoff * offsets) * np.kaiser(taps, RESAMPLE_FILTER_KAISER_BETA)
    kernel /= kernel.sum()  # độ lợi một chiều bằng 1: tín hiệu không đổi giữ nguyên
    padded = np.pad(signal, taps // 2, mode="edge")
    return np.convolve(padded, kernel, mode="valid")

# dòng 346
def _resample_pcm16(pcm_samples, *, source_sample_rate_hz, target_sample_rate_hz):
    if source_sample_rate_hz == target_sample_rate_hz:
        return pcm_samples.astype(np.int16, copy=True)
    target_sample_count = max(1, int(round(pcm_samples.size * target_sample_rate_hz / source_sample_rate_hz)))
    source_positions = np.arange(pcm_samples.size, dtype=np.float64)
    target_positions = np.linspace(0.0, float(pcm_samples.size - 1), num=target_sample_count, dtype=np.float64)
    signal = pcm_samples.astype(np.float64)
    if target_sample_rate_hz < source_sample_rate_hz:
        signal = _lowpass_before_downsampling(signal, source_sample_rate_hz=source_sample_rate_hz,
                                              target_sample_rate_hz=target_sample_rate_hz)
    resampled = np.interp(target_positions, source_positions, signal)        # nội suy tuyến tính
    return np.clip(np.rint(resampled), PCM16_MINIMUM_VALUE, PCM16_MAXIMUM_VALUE).astype(np.int16)
```

### Ghi nhớ nhóm 5
- 22 050 Hz → 16 000 Hz: N_đích = round(N × 16 000/22 050).
- Lọc FIR 129 hệ số, cửa sổ Kaiser β = 8, cắt 7 600 Hz, chuẩn hóa tổng = 1; sau đó nội suy tuyến tính.

---

## 6. Mạng, kích thước dữ liệu và thời gian

### 6.1 ★ Số khung gửi và thời gian truyền

**Công thức**

$$n_{khung} = \left\lceil \frac{B}{1024} \right\rceil, \qquad t_{truyền} \approx \frac{8B}{R}$$

- $B$: số byte; $R$: tốc độ truyền thực tế (bit/s) của Wi‑Fi.
- Thiết bị gửi **một khung mỗi vòng `loop()`**, nên thời gian thực tế còn phụ thuộc tốc độ vòng lặp.

**Ví dụ:** câu 4 s = 128 000 B → ⌈128 000/1 024⌉ = **125 khung**. Giả sử Wi‑Fi thực tế 5 Mbit/s → 8 × 128 000 / 5 000 000 ≈ **0,2 s**.

**Code** – `VT/src/voice/voice_manager.cpp:3404` (gửi phần còn lại, tối đa 1 024 B)

```cpp
const size_t remainingByteCount = recordingPcmByteCount_ - nextUploadByteOffset_;
const size_t requestedByteCount = remainingByteCount < config_.uploadChunkByteCount
                                ? remainingByteCount : config_.uploadChunkByteCount;   // min(còn lại, 1024)
```

Khung cuối có thể nhỏ hơn 1 024 B, nhưng luôn **chẵn byte** vì gateway kiểm tra `len(chunk) % 2 == 0` (`audio_stream.py:341`).

### 6.2 ★ Thời gian chờ và chu kỳ tự reset

**Công thức (cộng dồn các khâu khi khác mạng)**

$$T_{chu\ kỳ} \approx t_{khởi\ động} + t_{Wi\text{-}Fi} + t_{tìm\ gateway} + T_{chờ\ WS} + T_{trễ\ reset}$$

**Ví dụ (đối chiếu log ngày 29/11/2026):** ≈ 5 + 3 + 3 + (15 → thực tế khoảng 20) + 3 ≈ **33 s**. Log: khởi động 17:55:33 → reset 17:56:06.

**Bảng thời hạn liên quan**

| Hằng số | Giá trị | Vị trí |
|---|---|---|
| `WIFI_TIMEOUT_MS` | 30 000 ms | `.ino:193` |
| `WEBSOCKET_TIMEOUT_MS` | 15 000 ms | `.ino:196` |
| `RESTART_DELAY_MS` | 3 000 ms | `.ino:208` |
| `WIFI_LOST_RESTART_MS` | 600 000 ms (10 phút) | `.ino:212` |
| `GATEWAY_LOST_RESTART_MS` | 90 000 ms | `network_config.h:1032` |
| `VOICE_PROCESSING_TIMEOUT_MS` | 60 000 ms | `voice_state.h:483` |
| `AUDIO_DOWNLOAD_TIMEOUT_MS` | 30 000 ms | `network_config.h:328` |

**Code** – cách đo thời gian an toàn khi `millis()` tràn số (`.ino:2005`)

```cpp
} else if (currentTimeMs - gatewayLostSinceMs >= NetworkConfig::GATEWAY_LOST_RESTART_MS) {
    restartAfterConnectivityFailure("GATEWAY_LOST_TOO_LONG");
}
```

`millis()` là số 32 bit không dấu, tràn sau $2^{32}$ ms ≈ **49,7 ngày**. Viết `now − start ≥ T` (phép trừ không dấu) vẫn đúng khi tràn, còn viết `now ≥ start + T` thì sai.

### 6.3 ★ Phân rã độ trễ một lượt hỏi

**Công thức**

$$T_{gateway} = T_{Whisper} + T_{định\ tuyến\ /\ LLM} + T_{công\ cụ} + T_{Piper+gửi}$$

**Số liệu thật (câu hỏi 18:20 ngày 29/11/2026, câu dài 4,22 s):**

| Khâu | Thời gian |
|---|---|
| Whisper (bộ lọc VAD của Whisper bỏ 1,28 s im lặng) | 1,28 s |
| LLM chọn công cụ (luật không khớp vì nghe "hót") | ≈ 2,09 s |
| Kitchen MCP chạy `get_food_trends` | ≈ 0,16 s |
| Piper + gửi kết quả đến lúc thiết bị bắt đầu tải | ≈ 1,06 s |
| **Tổng phía gateway** | **≈ 4,6 s** |

**Hệ số thời gian thực (RTF) của Whisper:**

$$RTF = \frac{T_{xử\ lý}}{T_{âm\ thanh}} = \frac{1{,}28}{4{,}22} \approx 0{,}30$$

RTF < 1 nghĩa là nhận dạng nhanh hơn thời gian nói. Nếu câu đi đường luật thì bỏ được khoảng 2 s của LLM.

Đây là **một lần đo để học**; số liệu báo cáo (mục 3.6.2) đo riêng theo kế hoạch.

### Ghi nhớ nhóm 6
- n = ⌈B/1 024⌉; câu 4 s ≈ 125 khung.
- Khác mạng: chu kỳ reset ≈ 33 s.
- `now − start ≥ T` an toàn khi `millis()` tràn (49,7 ngày).
- Độ trễ gateway ≈ Whisper + LLM + công cụ + Piper; ví dụ 4,6 s, RTF Whisper ≈ 0,3.

---

## 7. Bảo mật

### 7.1 ★ HMAC-SHA256

**Công thức**

$$HMAC(K, m) = H\big((K' \oplus opad) \,\|\, H((K' \oplus ipad) \,\|\, m)\big)$$

- $H$ = SHA-256 (đầu ra 32 byte = 64 ký tự hex); $K'$ là khóa đệm đủ 64 byte.
- $ipad = 0x36$ lặp lại, $opad = 0x5C$ lặp lại; $\|$ là nối chuỗi, $\oplus$ là XOR.
- Không biết $K$ thì không tạo được chữ ký đúng; sửa một byte của $m$ thì chữ ký thay đổi hoàn toàn.

**Ba chỗ dùng HMAC trong dự án**

| Chỗ dùng | Thông điệp được ký | Khóa |
|---|---|---|
| Tin MQTT đơn mới (kiosk → bếp, trợ lý) | chuỗi `payload` JSON (có `ts`) | `MQTT_SHARED_SECRET` |
| Phản hồi tìm gateway (gateway → thiết bị) | `"TLB-GATEWAY|1|<nonce>|<port>"` | `GATEWAY_TOKEN` |
| So token (không phải HMAC nhưng cùng nguyên tắc) | SHA-256 của token | – |

**Code ký MQTT** – `SK/backend/mqtt_security.py`

```python
# Định dạng (phiên bản 2): {"v": 2, "sig": "<HMAC-SHA256 hex>", "payload": "<chuỗi JSON nội dung>"}
def compute_signature(secret: str, payload_text: str) -> str:
    return hmac.new(_secret_bytes(secret), payload_text.encode("utf-8"), hashlib.sha256).hexdigest()

def sign_message(body, secret, *, now=None) -> str:
    content = {key: value for key, value in body.items() if key != "secret"}   # không bao giờ chèn khóa
    content["ts"] = int(time.time() if now is None else now)                     # thời điểm ký (giây Unix)
    payload_text = json.dumps(content, ensure_ascii=False, separators=(",", ":"))
    signature = compute_signature(secret, payload_text)
    return json.dumps({"v": ENVELOPE_VERSION, "sig": signature, "payload": payload_text},
                      ensure_ascii=False, separators=(",", ":"))
```

**Code ký phản hồi tìm gateway** – `VT/gateway/src/voice_gateway/discovery.py:38–55`

```python
def sign_reply(token: str, nonce: str, port: int) -> str:
    message = f"{REPLY_PREFIX}|{PROTOCOL_VERSION}|{nonce}|{port}".encode("ascii")   # "TLB-GATEWAY|1|<nonce>|8000"
    return hmac.new(token.encode("utf-8"), message, hashlib.sha256).hexdigest()

# trả lời: "TLB-GATEWAY 1 <port> <chữ ký>"
return f"{REPLY_PREFIX} {PROTOCOL_VERSION} {port} {sign_reply(token, nonce, port)}".encode("ascii")
```

**Code kiểm tra trên thiết bị** – `VT/src/network/order_notifier.cpp:105–178`

```cpp
bool OrderNotifier::computeHmacHex(const char *message, size_t length, char out[65]) const {
    uint8_t digest[32];
    const mbedtls_md_info_t *info = mbedtls_md_info_from_type(MBEDTLS_MD_SHA256);
    if (info == nullptr) return false;
    if (mbedtls_md_hmac(info, (const unsigned char *) secret_, strlen(secret_),
                        (const unsigned char *) message, length, digest) != 0) return false;
    static const char hex[] = "0123456789abcdef";
    for (int i = 0; i < 32; ++i) {                 // 32 byte → 64 ký tự hex
        out[i * 2]     = hex[digest[i] >> 4];      // 4 bit cao
        out[i * 2 + 1] = hex[digest[i] & 0x0F];    // 4 bit thấp
    }
    out[64] = '\0';
    return true;
}

// trong verifyAndExtractOrderId
if (envelope["v"].as<int>() != 2 || !envelope["payload"].is<const char *>() || !envelope["sig"].is<const char *>()) return false;
const char *inner = envelope["payload"].as<const char *>();
const char *signature = envelope["sig"].as<const char *>();
char expected[65];
if (strlen(signature) != 64 || !computeHmacHex(inner, strlen(inner), expected)) return false;
// So sánh hằng thời gian.
uint8_t diff = 0;
for (size_t i = 0; i < 64; ++i) diff |= static_cast<uint8_t>(expected[i] ^ signature[i]);
if (diff != 0) return false;
```

### 7.2 ★ So sánh thời gian hằng số

**Nguyên tắc**

$$d = \bigvee_{i=0}^{n-1} (a_i \oplus b_i), \qquad a = b \iff d = 0$$

Luôn chạy đủ $n$ lần, bất kể sai ở vị trí nào, nên đo thời gian không đoán được ký tự nào đúng.

**Ví dụ vì sao cần:** chữ ký 64 ký tự hex, mỗi ký tự 16 khả năng. So sánh thường dừng ở ký tự sai đầu tiên → kẻ tấn công đoán từng ký tự: tối đa 64 × 16 = **1 024 lần thử** thay vì $16^{64} = 2^{256}$.

**Code:** thiết bị dùng vòng XOR ở trên; Python dùng `hmac.compare_digest`:

```python
# SK/backend/mqtt_security.py (verify_message)
expected = hmac.new(secret_bytes, payload_text.encode("utf-8"), hashlib.sha256).hexdigest()
if not hmac.compare_digest(expected, signature.strip().lower()):
    raise MqttMessageRejected("bad_signature")

# VT/gateway/src/voice_gateway/api/websocket.py:131 – băm trước để hai chuỗi luôn dài 32 byte
authenticated = hmac.compare_digest(
    hashlib.sha256(supplied_token.encode("utf-8")).digest(),
    hashlib.sha256(expected_token.strip().encode("utf-8")).digest(),
)
```

### 7.3 ☆ Cửa sổ thời gian chống phát lại

**Công thức** (giây Unix)

$$\text{từ chối nếu } ts > now + 30 \ \ \text{hoặc} \ \ now - ts > 120$$

- Cho phép đồng hồ bên ký **nhanh hơn tối đa 30 s**; tin cũ hơn **120 s** bị coi là phát lại.

**Ví dụ:** now = 1 000 000; ts = 999 950 (cách 50 s) → nhận; ts = 999 850 (cách 150 s) → từ chối "stale_message"; ts = 1 000 040 (tương lai 40 s) → từ chối.

**Code** – `SK/backend/mqtt_security.py` (`verify_message`), kiosk gọi với `max_age_seconds=120` (`SK/kiosk_app/bridge.py:296–302`)

```python
if max_age_seconds is not None:
    timestamp = float(content["ts"])
    current = time.time() if now is None else now
    # Cho phép lệch đồng hồ 30 giây về phía tương lai.
    if timestamp > current + 30 or current - timestamp > max_age_seconds:
        raise MqttMessageRejected("stale_message")
```

Thiết bị trợ lý không có đồng hồ thực đồng bộ nên **không** kiểm tra `ts`; thay vào đó bỏ qua tin trùng mã đơn vừa báo (`order_notifier.cpp:95`: `strncmp(orderId, lastOrderId_, ...) == 0 → return`).

### 7.4 ☆ Nonce khi tìm gateway

Thiết bị gửi `TLB-DISCOVER 1 <nonce>`, nonce = 32 ký tự hex = **128 bit** ngẫu nhiên. Chữ ký trả về gắn với đúng nonce đó, nên kẻ giả mạo không dùng lại được câu trả lời cũ. Xác suất đoán trúng một nonce: $2^{-128} ≈ 2{,}9 × 10^{-39}$.

### Ghi nhớ nhóm 7
- HMAC-SHA256 → 32 byte = 64 hex; dùng cho MQTT đơn mới và tìm gateway.
- So sánh hằng thời gian: OR của XOR từng byte; Python `hmac.compare_digest`.
- Chống phát lại: ts không lệch tương lai quá 30 s, không cũ quá 120 s.
- Nonce 128 bit cho tìm gateway.

---

## 8. Nghiệp vụ quán (kiosk và bếp)

### 8.1 ★ Tổng tiền đơn và số tiền trên mã QR

**Công thức**

$$Tổng = \sum_{i} p_i \times q_i$$

- $p_i$: đơn giá món $i$; $q_i$: số lượng.
- Mã QR SePay mang **đúng số tiền** (`amount`) và **mã đơn** (`des`) để ngân hàng điền sẵn.

**Ví dụ:** 2 trà sữa × 35 000 + 1 bánh mì × 25 000 = 70 000 + 25 000 = **95 000 đ**.

**Code**

```python
# SK/kiosk_app/bridge.py:1418
def _calculate_total(self):
    self._total_price = sum(float(item.get("price", 0)) * int(item.get("qty", 0)) for item in self._cart_items)

# SK/kiosk_app/bridge.py:1385 – đường dẫn ảnh QR
qr_url = (f"https://qr.sepay.vn/img"
          f"?acc={MY_BANK_ACC}&bank={MY_BANK_NAME}"
          f"&amount={int(order_amount_snapshot)}"      # số tiền nguyên
          f"&des={order_code}"                          # nội dung = mã đơn DH########
          f"&template=compact")
```

Webhook nhận giao dịch tìm mã đơn bằng mẫu `DH\d{8}` (`SK/servers/webhook_server.py:34`): mã có **10⁸ = 100 triệu** giá trị.

### 8.2 ★ Trừ kho theo công thức món

**Công thức** (cho mỗi nguyên liệu $j$)

$$R_j = \sum_{i \in đơn} c_{ij} \times q_i, \qquad Tồn_j \leftarrow \max(0,\ Tồn_j - R_j)$$

$$Thiếu_j = R_j - Tồn_j \ \ (\text{nếu } R_j > Tồn_j), \qquad \text{sắp hết nếu } Tồn_j \le Ngưỡng_j$$

- $c_{ij}$: định lượng nguyên liệu $j$ cho **một phần** món $i$ (cột `qty_per_unit` của bảng `recipe`).
- Khách đã trả tiền nên đơn vẫn được chốt dù thiếu kho; tồn kho dừng ở 0 và ghi cảnh báo để kiểm kê.

**Ví dụ:** đơn gồm 2 trà sữa (mỗi ly 0,2 L sữa, 30 g trân châu) và 1 cà phê sữa (0,05 L sữa).
- Sữa: R = 0,2 × 2 + 0,05 × 1 = **0,45 L**. Tồn 1,0 L → còn 0,55 L.
- Trân châu: R = 30 × 2 = **60 g**. Tồn 40 g → thiếu 20 g, tồn về 0, có cảnh báo.

**Code** – `SK/backend/database.py:524–613` (trong một giao dịch `BEGIN IMMEDIATE`)

```python
required = {}
for item in normalized_items:
    rows = conn.execute("""
        SELECT r.ingredient_id, r.qty_per_unit, i.name, i.unit, i.quantity, i.low_stock_threshold
        FROM recipe r JOIN ingredient i ON i.id = r.ingredient_id
        WHERE r.product_id = ?""", (item["product_id"],)).fetchall()
    for row in rows:
        ingredient_id = int(row["ingredient_id"])
        if ingredient_id not in required:
            required[ingredient_id] = {"id": ingredient_id, "name": row["name"], "unit": row["unit"],
                                       "available": float(row["quantity"]), "required": 0.0}
        required[ingredient_id]["required"] += float(row["qty_per_unit"]) * item["qty"]      # R_j += c_ij × q_i

for info in required.values():
    if info["available"] < info["required"]:
        result["insufficient_stock"].append({..., "missing": info["required"] - info["available"]})

for info in required.values():
    conn.execute("UPDATE ingredient SET quantity = MAX(0, quantity - ?) WHERE id = ?",     # không âm
                 (info["required"], info["id"]))

rows = conn.execute("""SELECT id, name, unit, quantity, low_stock_threshold FROM ingredient
                       WHERE quantity <= low_stock_threshold ORDER BY quantity ASC, name ASC""").fetchall()
result["low_stock"] = [dict(row) for row in rows]                                          # sắp hết
```

### 8.3 ★ Doanh thu theo kỳ

**Công thức**

$$Doanh\ thu = \sum_{đơn\ \in\ kỳ,\ trạng\ thái = PAID} total\_amount, \qquad Số\ đơn = \#\{đơn \in kỳ,\ PAID\}$$

- Thời điểm tính kỳ: `COALESCE(closed_at, created_at)` (lúc chốt thanh toán; đơn cũ chưa có thì lấy lúc tạo).
- Kỳ: hôm nay; **7 ngày gần nhất** (hôm nay và 6 ngày trước); tháng này; năm nay.
- Biểu đồ: kỳ "ngày" gom theo giờ (`%H:00`), các kỳ khác gom theo ngày (`%d/%m`).

**Ví dụ:** hôm nay có 3 đơn PAID 95 000, 40 000, 65 000 và 1 đơn EXPIRED 50 000 → doanh thu **200 000 đ**, **3 đơn** (đơn hết hạn không tính).

**Code** – `SK/backend/database.py:673–719`

```python
_PAID_TIME = "COALESCE(closed_at, created_at)"
_PERIOD_FILTERS = {
    "day":   f"DATE({_PAID_TIME}) = DATE('now', 'localtime')",
    "week":  f"DATE({_PAID_TIME}) >= DATE('now', 'localtime', '-6 days')",
    "month": f"strftime('%Y-%m', {_PAID_TIME}) = strftime('%Y-%m', 'now', 'localtime')",
    "year":  f"strftime('%Y', {_PAID_TIME}) = strftime('%Y', 'now', 'localtime')",
}

def get_stats_data(period='month'):
    date_filter = _period_filter(period)
    if period == "day":
        label_sql, order_sql = f"strftime('%H:00', {_PAID_TIME})", f"strftime('%H', {_PAID_TIME})"
    else:
        label_sql, order_sql = f"strftime('%d/%m', {_PAID_TIME})", f"DATE({_PAID_TIME})"
    with _open_db() as conn:
        row = conn.execute(f'''SELECT COALESCE(SUM(total_amount), 0), COUNT(*) FROM orders
                               WHERE payment_status = 'PAID' AND {date_filter}''').fetchone()
        revenue, count = int(row[0] or 0), int(row[1] or 0)
        rows = conn.execute(f'''SELECT {label_sql} AS day, SUM(total_amount) AS total FROM orders
                                WHERE payment_status = 'PAID' AND {date_filter}
                                GROUP BY {order_sql} ORDER BY {order_sql} ASC''').fetchall()
        chart = [{"day": r["day"], "total": int(r["total"] or 0)} for r in rows]
    return {"revenue": revenue, "orders": count, "chart": chart}
```

### 8.4 ☆ Đơn chờ thanh toán quá hạn

**Quy tắc:** đơn `PENDING` tạo trước thời điểm $now - 10$ phút → chuyển `EXPIRED` (gọi lúc kiosk khởi động, phòng khi kiosk tắt giữa chừng). Tiền về sau đó thì thành `LATE_PAID`.

**Code** – `SK/backend/database.py:387–404`

```python
def expire_stale_pending_orders(max_age_minutes=10):
    cursor = conn.execute("""
        UPDATE orders SET payment_status = 'EXPIRED', closed_at = datetime('now', 'localtime')
        WHERE payment_status = 'PENDING' AND created_at <= datetime('now', 'localtime', ?)""",
        (f"-{int(max_age_minutes)} minutes",))
```

### 8.5 ★ Thời gian chờ của đơn bếp và đơn trễ

**Công thức**

$$t_{chờ} = \left\lfloor \frac{now - created\_at}{60} \right\rfloor \text{ phút}, \qquad trễ \iff t_{chờ} \ge 15$$

**Ví dụ:** đơn tạo 10:02:40, bây giờ 10:20:10 → 1 050 s → ⌊17,5⌋ = **17 phút** ≥ 15 → **trễ**. Đơn tạo 10:06:00 → 14 phút → chưa trễ.

**Code** – `VT/services/kitchen_mcp/src/kitchen_mcp/data_source.py:722–752`, `config.py:37`

```python
DEFAULT_DELAYED_ORDER_MINUTES: Final[int] = 15

waiting_seconds = (current_time - created_at).total_seconds()
if waiting_seconds < 0:
    raise KitchenDataSourceError("pending order created_at cannot be in the future")
waiting_minutes = int(waiting_seconds // 60)                           # làm tròn xuống
queue_orders.append({
    "order_id": order.get("order_id", ""),
    "waiting_minutes": waiting_minutes,
    "delayed": waiting_minutes >= self._settings.delayed_order_minutes,   # ≥ 15 phút
    ...
})
```

### 8.6 ★ Định lượng cho số phần và nhu cầu của các đơn chờ

**Công thức**

$$Định\ lượng_j(s) = c_{ij} \times s \quad (\text{món } i,\ s \text{ phần})$$

$$D_j = \sum_{đơn\ chờ}\ \sum_{món} c_{ij} \times q, \qquad Thiếu_j = \max(D_j - Tồn_j,\ 0), \qquad Đủ \iff \forall j:\ Thiếu_j = 0$$

**Ví dụ:** "làm 3 phần trà sữa cần bao nhiêu sữa?" → 0,2 × 3 = **0,6 L**.

**Code** – `VT/services/kitchen_mcp/src/kitchen_mcp/data_source.py`

```python
# 610 – trợ lý trả lời "làm N phần món X cần gì"
def calculate_recipe_requirements(self, *, product_id, servings):
    """Tính định lượng nguyên liệu cho số phần."""
    if isinstance(servings, bool) or not isinstance(servings, int) or servings < 1:
        raise ValueError("servings must be a positive integer")
    for item in self.get_product_recipe(product_id):
        qty_per_unit = float(item["qty_per_unit"])
        requirements.append({..., "qty_per_unit": qty_per_unit, "servings": servings,
                             "required_quantity": qty_per_unit * servings, "unit": item["unit"]})

# 933 – cộng dồn nhu cầu các đơn đang chờ: demand[j]["required_quantity"] += qty_per_unit × quantity
# 1067 – so với tồn kho
missing_quantity = max(required_quantity - available_quantity, 0.0)
ingredient_sufficient = missing_quantity == 0.0
... "sufficient": all(item["sufficient"] for item in items)
```

> **Lưu ý logic đã biết (chưa sửa):** kho đã bị trừ ngay khi đơn chuyển sang PAID (mục 8.2). Các đơn đang chờ bếp đều đã PAID, nên khi `check_pending_orders_inventory` lấy nhu cầu của chúng so với tồn kho hiện tại thì phần nguyên liệu đó **bị tính hai lần**. Nếu hội đồng hỏi, cần nói rõ: chức năng này cho biết "tồn kho hiện tại có đủ làm lại các đơn chờ không", chưa phải "còn thiếu bao nhiêu". Hướng sửa: so nhu cầu với 0 (vì đã trừ), hoặc dùng tồn kho trước khi trừ.

### Ghi nhớ nhóm 8
- Tổng = Σ giá × số lượng; QR mang đúng số tiền và mã đơn `DH########`.
- Trừ kho R_j = Σ c_ij × q_i, không cho âm; thiếu thì vẫn chốt và cảnh báo; sắp hết khi tồn ≤ ngưỡng.
- Doanh thu = tổng `total_amount` đơn PAID trong kỳ, theo `COALESCE(closed_at, created_at)`.
- PENDING quá 10 phút → EXPIRED.
- t_chờ = ⌊giây/60⌋; trễ khi ≥ 15 phút.
- Định lượng N phần = c × N; nhu cầu đơn chờ có lưu ý tính hai lần.

---

## 9. Phân tích xu hướng món ăn

### 9.1 ★ Hai cửa sổ thời gian

**Quy tắc** (mặc định $W = 14$ ngày, cho phép 1–30)

$$[now - W,\ now] = \text{kỳ hiện tại}, \qquad [now - 2W,\ now - W) = \text{kỳ trước}$$

- Chỉ đọc bài trong $2W$ ngày gần nhất; bài có thời điểm sau $now + 1$ giờ bị bỏ (sai giờ).
- Kỳ hiện tại dùng để **đếm và xếp hạng**; kỳ trước chỉ dùng để biết món có **mới xuất hiện** không: `is_new = (previous_count == 0)`.

### 9.2 ★ Điều kiện để được coi là xu hướng

$$\#bài_{hiện\ tại} \ge 2 \quad \text{và} \quad \#nguồn_{hiện\ tại} \ge 2$$

Một bài lẻ, hoặc một trang tự đăng nhiều lần, không thành "xu hướng".

### 9.3 ★ Điểm xu hướng

**Công thức**

$$Điểm = n_{bài} + n_{tín\ hiệu} + 2\,(n_{nguồn} - 1)$$

- $n_{bài}$: số bài nhắc món (sau khi bỏ tiêu đề trùng).
- $n_{tín\ hiệu}$: số bài có từ như *gây sốt, trào lưu, hot trend, viral, đổ xô, xếp hàng, hút khách, thịnh hành, hot*…
- $n_{nguồn}$: số nguồn khác nhau (báo, trang). Mỗi nguồn thêm được **2 điểm** vì nhiều nguồn độc lập cùng nhắc là dấu hiệu mạnh nhất.
- Bằng điểm thì món có bài **mới nhất** đứng trước.

**Ví dụ tính từ dữ liệu thật** (`food_trends.db` trên laptop, cửa sổ 14 ngày, cập nhật 29/11/2026, 218 bài trong kỳ)

| Món | Bài | Tín hiệu | Nguồn | Điểm | Mới? |
|---|---|---|---|---|---|
| croissant kẹp giò chả | 10 | 10 | 10 | 10 + 10 + 2×9 = **38** | có |
| trà sữa | 4 | 3 | 4 | 4 + 3 + 2×3 = **13** | không |
| matcha biscoff | 4 | 3 | 3 | 4 + 3 + 2×2 = **11** | có |

**Code** – `VT/services/kitchen_mcp/src/kitchen_mcp/trends/analysis.py`

```python
DEFAULT_WINDOW_DAYS: Final[int] = 14
MIN_ARTICLES: Final[int] = 2
MIN_PUBLISHERS: Final[int] = 2
STALE_AFTER_HOURS: Final[float] = 48.0

@dataclass
class _Cluster:
    head: str
    key: frozenset[str]
    names: Counter[str] = field(default_factory=Counter)
    current: list[StoredArticle] = field(default_factory=list)
    previous_count: int = 0
    signal_count: int = 0

    @property
    def publishers(self) -> set[str]:
        return {article.publisher.casefold() for article in self.current}

    @property
    def score(self) -> int:
        return len(self.current) + self.signal_count + 2 * (len(self.publishers) - 1)

def rank_trends(articles, *, now, window_days=DEFAULT_WINDOW_DAYS, limit=DEFAULT_LIMIT, menu_names=None):
    window_start = now - timedelta(days=window_days)
    previous_start = window_start - timedelta(days=window_days)
    clusters = []
    for article in _dedupe(articles):                                    # bỏ tiêu đề trùng
        if article.published_at < previous_start or article.published_at > now + timedelta(hours=1):
            continue
        in_current = article.published_at >= window_start
        signal = has_trend_signal(article.title)
        for mention in extract_dishes(article.title):
            cluster = _find_cluster(clusters, mention)                   # gộp các cách viết cùng món
            if in_current:
                cluster.names[mention.name] += 1
                cluster.current.append(article)
                cluster.signal_count += int(signal)
            else:
                cluster.previous_count += 1
    qualified = [c for c in clusters
                 if len(c.current) >= MIN_ARTICLES and len(c.publishers) >= MIN_PUBLISHERS]
    qualified.sort(key=lambda c: (-c.score, -max(a.published_at for a in c.current).timestamp()))
    ...
    "is_new": cluster.previous_count == 0,
```

### 9.4 ★ Gộp các cách viết của cùng một món (độ trùng ≥ 60%)

**Bước 1 – tạo khóa:** chữ thường → thay từ đồng nghĩa (*bánh sừng bò → croissant, chả lụa/giò lụa → giò chả, mỳ → mì, hamburger → burger*…) → bỏ từ chỉ xuất xứ, kiểu (*pháp, việt, hàn, kiểu, món, kẹp, mini*…) → **từ đầu món** + **tập từ khóa** $K$.

**Bước 2 – so khớp:**

$$cùng\ món \iff head_A = head_B \ \ \text{và} \ \ \frac{|K_A \cap K_B|}{\min(|K_A|, |K_B|)} \ge 0{,}6$$

Chia cho tập **nhỏ hơn**: tên ngắn nằm gần trọn trong tên dài thì vẫn coi là cùng món.

**Ví dụ tính**
- "croissant kẹp giò chả" → head *croissant*, K = {croissant, giò, chả}.
- "bánh sừng bò pháp kẹp giò chả việt" → đổi đồng nghĩa và bỏ từ xuất xứ → head *croissant*, K = {croissant, giò, chả}.
- Giao = 3, min = 3 → 3/3 = 1,0 ≥ 0,6 → **cùng món**.
- "trà sữa trân châu đường đen" (K có 6 từ) và "trà sữa" (K = {trà, sữa}): giao 2, min 2 → 1,0 → cùng món.
- "trà sữa" và "trà đào": head khác (*trà sữa* ≠ *trà*) → **khác món**.

**Code** – `VT/services/kitchen_mcp/src/kitchen_mcp/trends/extraction.py:110–172`

```python
def dish_key(name: str) -> tuple[str, frozenset[str]]:
    """(từ đầu món, tập từ khóa) của một tên món hoặc tên sản phẩm trong thực đơn."""
    text = _apply_synonyms(_normalize(name))
    for ignored in sorted(_IGNORED_KEY_WORDS, key=len, reverse=True):
        text = re.sub(rf"(?<!\w){re.escape(ignored)}(?!\w)", " ", text)
    text = " ".join(text.split())
    head_match = _HEAD_PATTERN.search(text)
    head = " ".join(head_match.group(0).split()) if head_match else ""
    words = set(re.findall(r"[^\W\d_]+", text))
    return head, frozenset(words)

def same_dish(first, second) -> bool:
    """Hai tên cùng một món: cùng từ đầu món và trùng ít nhất 60 % số từ của tên ngắn hơn."""
    head_a, key_a = (first.head, first.key) if isinstance(first, DishMention) else first
    head_b, key_b = (second.head, second.key) if isinstance(second, DishMention) else second
    if not head_a or head_a != head_b or not key_a or not key_b:
        return False
    overlap = len(key_a & key_b)
    return overlap / min(len(key_a), len(key_b)) >= 0.6
```

Tách tên món (`extract_dishes`, dòng 130): tìm từ đầu món (bánh, bún, trà sữa, croissant…), lấy thêm **tối đa 6 từ** phía sau, dừng ở dấu câu, chữ số hoặc từ dừng (*ở, giá, gây, đang…*). Ví dụ "Croissant kẹp giò chả giá 19.600 đồng đang gây sốt" → "croissant kẹp giò chả".

### 9.5 ☆ Độ mới của dữ liệu và thời gian lưu

$$h = \frac{now - t_{lần\ thu\ gần\ nhất}}{3600}, \qquad stale \iff h > 48$$

- Bộ thu chạy 06:30 mỗi ngày; quá 48 giờ không thu được thì trợ lý báo dữ liệu đã cũ.
- Bài cũ hơn **60 ngày** bị xóa khỏi CSDL (`store.py:22`, `RETENTION_DAYS = 60`).

**Code** – `analysis.py:146–179`

```python
articles = load_articles(db_path, since=now - timedelta(days=2 * window_days))    # chỉ nạp 2W ngày
hours = max(0.0, (now - updated_at).total_seconds() / 3600)
return {
    "hours_since_update": round(hours, 1),
    "stale": hours > STALE_AFTER_HOURS,                                              # > 48 giờ
    "article_count": sum(1 for a in articles if a.published_at >= now - timedelta(days=window_days)),
    "menu_checked": menu_names is not None,
    ...
}
```

### 9.6 ☆ Hạn mức YouTube Data API

$$Chi\ phí/ngày = n_{truy\ vấn} \times 100 = 2 \times 100 = 200 \text{ đơn vị}, \qquad \frac{200}{10\,000} = 2\%$$

- Mỗi lệnh `search.list` tốn 100 đơn vị; mỗi lệnh lấy tối đa `maxResults = 25` video (`sources.py:143`).
- Hạn mức miễn phí 10 000 đơn vị/ngày → dùng 2%; tối đa được 100 lệnh tìm kiếm/ngày.

### Ghi nhớ nhóm 9
- Kỳ hiện tại W = 14 ngày; kỳ trước chỉ để đánh dấu "món mới".
- Đủ điều kiện: ≥ 2 bài và ≥ 2 nguồn.
- Điểm = bài + tín hiệu + 2 × (nguồn − 1); ví dụ thật croissant kẹp giò chả = 38.
- Cùng món: cùng từ đầu món và trùng ≥ 60% số từ của tên ngắn hơn.
- Cũ khi > 48 giờ; giữ 60 ngày; YouTube dùng 200/10 000 đơn vị/ngày.

---

## 10. Bảng tra nhanh và câu hỏi ôn tập

### Bảng tra nhanh các hằng số

| Đại lượng | Giá trị | File |
|---|---|---|
| Tần số lấy mẫu | 16 000 Hz | `audio_config.h:25` |
| Tần số SCK | 1,024 MHz (64 × f_s) | báo cáo (2.1), (2.2) |
| Byte/giây | 32 000 | `audio_config.h:52` |
| Khung xử lý | 256 mẫu = 16 ms | `audio_config.h:90, 134` |
| Khung gửi | 1 024 B | `network_config.h:363` |
| Ghi tối đa | 25 s (800 KB) | `voice_state.h:456` |
| Pre-roll | 400 ms (12 800 B) | `audio_config.h:326` |
| DC blocker α | 0,995 (f_c ≈ 12,7 Hz) | `audio_config.h:186` |
| Lọc thông cao | 80 Hz (α ≈ 0,9695) | `audio_config.h:199` |
| AGC | mục tiêu 6 000; G 0,5–4; k 0,25/0,02; cổng 250 | `audio_config.h:209–224` |
| Soft limiter | 28 000 | `audio_config.h:234` |
| Cắt đỉnh | ≥ 32 000, từ 3 mẫu | `audio_config.h:253–256` |
| Nền nhiễu | ban đầu 1 000; [100; 20 000]; α 0,85/0,995; hiệu chuẩn 50 khung | `audio_config.h:269–281`, `noise_estimator.h:720–770` |
| VAD | 3 × nền, sàn 700; mạnh 1 800; nhả 0,65; 3 (2) khung bắt đầu; 8 khung + 700 ms kết thúc; ≥ 250 ms | `audio_config.h:291–319`, `voice_activity_detector.h:980–1011` |
| Âm lượng | 60% = 0 dB; +1,5 dB/10% trên; −3 dB/10% dưới | `audio_player.cpp:1369` |
| Piper | 22 050 → 16 000 Hz; FIR 129, Kaiser 8, cắt 7 600 Hz | `piper_service.py:64–66` |
| Tải âm thanh | ≤ 2 MB (≈ 65,5 s); 30 s | `network_config.h:323–329` |
| Chống phát lại MQTT | tương lai ≤ 30 s, cũ ≤ 120 s | `mqtt_security.py` |
| Hết hạn chờ trả tiền | 10 phút | `database.py:387` |
| Đơn trễ | ≥ 15 phút | `kitchen_mcp/config.py:37` |
| Xu hướng | 14 ngày; ≥ 2 bài, ≥ 2 nguồn; cũ > 48 giờ; giữ 60 ngày | `trends/analysis.py`, `trends/store.py` |
| Gộp món | trùng ≥ 60% | `trends/extraction.py:162` |

### Câu hỏi ôn tập (tự tính rồi đối chiếu)

1. Nếu tăng $f_s$ lên 22 050 Hz thì $f_{SCK}$ bằng bao nhiêu? Một câu 5 s tốn bao nhiêu byte?
2. Khung 256 mẫu kéo dài bao lâu? Trong 1 giây có bao nhiêu khung?
3. Một khe I²S chứa `0xFFFF8000` (số âm). Sau hai lần dịch 8 bit được giá trị 16 bit nào?
4. Tính dBFS của RMS 3 000. Tín hiệu này to hơn ngưỡng 700 bao nhiêu dB?
5. Vì sao RMS trong code trừ trung bình trước? Cho ví dụ hai khung có RMS bằng nhau dù lệch DC khác nhau.
6. Tính tần số cắt của DC blocker nếu α = 0,99.
7. Người nói nhỏ RMS 2 000, độ lợi hiện tại 1,0. Sau 1 khung và 2 khung, độ lợi bằng bao nhiêu?
8. Đầu vào giới hạn mềm là 45 000. Tính đầu ra.
9. Âm lượng 40% tương ứng bao nhiêu dB và hệ số Q8 bao nhiêu?
10. Nền nhiễu 800, một khung RMS 1 700 đến. Nền nhiễu mới bằng bao nhiêu? Nếu khung là 1 700 nhưng nền nhiễu chỉ 600 thì sao?
11. Nền nhiễu 800: tính T_nói, T_nhả. Một người nói RMS 2 000 thì cần bao nhiêu ms để xác nhận bắt đầu?
12. Vì sao kết thúc nói cần cả "8 khung" lẫn "700 ms"? Điều kiện nào thực sự quyết định?
13. Câu trả lời Piper dài 4 s ở 22 050 Hz: sau khi đổi về 16 kHz có bao nhiêu mẫu, file WAV bao nhiêu byte?
14. Câu hỏi 6 s cần bao nhiêu khung WebSocket?
15. `millis()` đang là 4 294 960 000, `start` = 4 294 900 000. Sau khi tràn số, `millis()` = 30 000. Tính `millis() − start` (không dấu) và cho biết điều kiện 90 s đã thỏa chưa.
16. Vì sao so sánh chữ ký phải dùng thời gian hằng số? Đoán từng ký tự cần tối đa bao nhiêu lần thử?
17. Tin MQTT có ts = now − 100 s thì có bị từ chối không? ts = now + 45 s thì sao?
18. Đơn gồm 3 cà phê sữa (0,05 L sữa mỗi ly) và 1 trà sữa (0,2 L). Tồn 0,3 L. Tính lượng sữa cần, thiếu, tồn sau khi trừ.
19. Đơn tạo lúc 14:50:30, bây giờ 15:05:20. Chờ bao nhiêu phút, có trễ không?
20. Một món có 5 bài, 2 bài có từ "gây sốt", từ 3 nguồn. Tính điểm. Món đó có đủ điều kiện không nếu 5 bài chỉ từ 1 nguồn?
21. "bún bò huế" và "bún bò": có cùng món không? "bún bò" và "bún chả" thì sao?
22. Nếu thêm 3 từ khóa YouTube nữa thì dùng bao nhiêu phần trăm hạn mức?

<details>
<summary>Đáp án gợi ý</summary>

1. 64 × 22 050 = 1 411 200 Hz; 22 050 × 2 × 5 = 220 500 B.
2. 16 ms; 62,5 khung (code lấy 62).
3. `0xFFFF8000 >> 8 = 0xFFFFFF80` (−128, 24 bit) → `>> 8 = 0xFFFFFFFF` (−1).
4. 20·log₁₀(3 000/32 767) ≈ −20,8 dBFS; 20·log₁₀(3 000/700) ≈ 12,6 dB.
5. Để RMS chỉ đo phần dao động; ví dụ ở mục 2.1.
6. 0,01 × 16 000 / 2π ≈ 25,5 Hz.
7. G_đích = 3; sau 1 khung 1 + 2 × 0,02 = 1,04; sau 2 khung 1,04 + 1,96 × 0,02 ≈ 1,079.
8. e = 17 000; 28 000 + 4 767 × 17 000 / 21 767 ≈ 31 723.
9. (40 − 60) × 0,30 = −6 dB; 256 × 10^(−0,3) ≈ 128.
10. 1 700 > 2 × 800 = 1 600 → bị từ chối, giữ 800. Với nền 600: 1 700 > 1 200 → cũng bị từ chối.
11. T_nói = 2 400, T_nhả = 1 560; 2 000 < 2 400 → chưa là ứng viên, không bắt đầu. (Nếu RMS 2 500: ≥ 1 800 nên là tiếng mạnh → 2 khung = 32 ms.)
12. Hai điều kiện cùng phải đúng; 700 ms (≈ 44 khung) dài hơn 8 khung (128 ms) nên thời gian im lặng thực sự quyết định; 8 khung là điều kiện phụ chống đếm sai.
13. 88 200 × 16 000/22 050 = 64 000 mẫu; 44 + 128 000 = 128 044 B.
14. 192 000 / 1 024 = 187,5 → 188 khung.
15. (2³² − 4 294 900 000) + 30 000 = 67 296 + 30 000 = 97 296 ms ≥ 90 000 → đã thỏa.
16. Tránh lộ vị trí ký tự sai qua thời gian; tối đa 64 × 16 = 1 024 lần.
17. now − ts = 100 ≤ 120 → nhận. ts lớn hơn now + 30 → từ chối.
18. Cần 0,05 × 3 + 0,2 = 0,35 L; thiếu 0,05 L; tồn về 0, có cảnh báo.
19. 890 s → 14 phút → chưa trễ.
20. 5 + 2 + 2 × 2 = 11; chỉ 1 nguồn → không đủ điều kiện (cần ≥ 2 nguồn).
21. Cùng head "bún"; K {bún, bò, huế} và {bún, bò}: giao 2/min 2 = 1,0 → cùng món. "bún bò" và "bún chả": giao {bún} = 1/2 = 0,5 < 0,6 → khác món.
22. 5 × 100 = 500 → 5%.

</details>
