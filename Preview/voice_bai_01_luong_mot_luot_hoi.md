# Voice_Test – Bài 1. Luồng một lượt hỏi từ đầu đến cuối

> Repo: `Voice_Test/voice_assistant_edge_ai` (nhánh `sua-loi-buoi-9`). Mọi đường dẫn dưới đây tính từ thư mục này.
> Code trong repo viết rất dàn trải (mỗi tham số một dòng). Các đoạn trích dưới đây **gộp dòng cho gọn, giữ nguyên nội dung**; số dòng là số dòng thật trong file để mở ra đối chiếu.
> Mỗi mục gồm: ① Khái niệm · ② Trong đồ án (kèm code) · ③ Vì sao / Nếu không · ④ Ghi nhớ.

Mục lục
- 1.1. Kết nối và phiên làm việc giữa thiết bị và gateway
- 1.2. Máy trạng thái trên thiết bị
- 1.3. Các gói tin trong một lượt hỏi (giao thức)
- 1.4. Xử lý bên trong gateway (3 tầng)
- 1.5. Trả âm thanh và phát loa
- 1.6. Tổng hợp sơ đồ và lưu đồ
- 1.7. Số liệu thật một lượt hỏi và câu hỏi ôn tập

---

## 1.1. Kết nối và phiên làm việc giữa thiết bị và gateway

### ① Khái niệm

**Client – server.** Thiết bị trợ lý (ESP32-S3) là *client*: chủ động kết nối và gửi yêu cầu. Voice Gateway trên laptop là *server*: lắng nghe ở cổng 8000, nhận, xử lý và trả kết quả.

**HTTP và WebSocket.**
- HTTP: hỏi – đáp. Client gửi một yêu cầu, server trả một phản hồi rồi coi như xong; server không tự gửi gì nếu client không hỏi.
- WebSocket: mở **một kết nối lâu dài, hai chiều đồng thời (full-duplex)**; sau khi mở, hai bên gửi bất cứ lúc nào cho đến khi một bên đóng.

**Bắt tay (handshake).**
1. Client gửi yêu cầu HTTP có `Upgrade: websocket`.
2. Server đồng ý, trả **101 Switching Protocols**. Từ đó cùng kết nối TCP chỉ trao đổi **khung (frame)**: khung văn bản (JSON) hoặc khung nhị phân (âm thanh).
3. Lúc bắt tay hai bên thỏa thuận **subprotocol** (`Sec-WebSocket-Protocol`), tức tên "ngôn ngữ riêng" dùng trên kết nối.

**Phiên (session).** Mỗi kết nối là một phiên, server cấp **ngữ cảnh riêng**: bộ đệm âm thanh, mã kết nối, mã thiết bị. Nhiều thiết bị cùng kết nối không lẫn dữ liệu.

**Bearer token.** Lúc bắt tay client gửi `Authorization: Bearer <token>`; server so với token cấu hình, sai hoặc thiếu thì đóng kết nối.

**So sánh thời gian hằng số.** So chuỗi thường dừng ở ký tự sai đầu tiên → đo thời gian phản hồi có thể đoán dần token (*timing attack*). So sánh hằng số luôn chạy hết chuỗi.

### ② Trong đồ án

**Cấu hình phía thiết bị** – `src/config/network_config.h`

```cpp
// dòng 89
constexpr uint16_t GATEWAY_WEBSOCKET_PORT = 8000;
// dòng 124
constexpr char WEBSOCKET_VOICE_ENDPOINT[] = "/ws/voice";
// dòng 127
constexpr char WEBSOCKET_SUBPROTOCOL[] = "smart-kiosk-voice-v1";
```

**Mở kết nối** – `src/network/websocket_audio_client.cpp:532–558`

```cpp
if (authorizationHeader_.length() > 0) {
    socket_.setExtraHeaders(authorizationHeader_.c_str());   // "Authorization: Bearer <token>"
}
if (config_.useTls) {                                         // hiện = false (ws://)
    socket_.beginSSL(config_.host, config_.port, config_.path, nullptr, config_.subprotocol);
} else {
    socket_.begin(config_.host, config_.port, config_.path, config_.subprotocol);
    // → ws://<IP laptop>:8000/ws/voice , subprotocol smart-kiosk-voice-v1
}
```

Token nằm trong `src/config/secrets.h` (không đưa lên git). IP laptop không ghi cứng mà được tìm tự động (`resolveGatewayAddress()` trong `.ino`): (1) hỏi UDP có chữ ký → (2) địa chỉ tìm được lần trước → (3) `secrets.h`.

**Trình tự khởi động của thiết bị trợ lý** – `voice_assistant_edge_ai.ino` (tầng `RuntimePhase`)

| Bước | Giai đoạn | Dòng |
|---|---|---|
| Quét sóng, chọn mạng mạnh nhất trong 2 mạng đã biết | `chooseWifiNetwork()` trong `setup()` | 1869 |
| Chờ Wi‑Fi (tối đa 30 s, quá thì reset) | `WAITING_FOR_WIFI` | 2065 |
| Tìm gateway | `resolveGatewayAddress()` | 2074 |
| Mở WebSocket kèm token | `STARTING_WEBSOCKET` → `webSocketAudioClient.connect()` | 2108, 2131 |
| Chờ gateway chấp nhận (tối đa 15 s, quá thì reset) | `WAITING_FOR_WEBSOCKET` → `isReady()` | 2159, 2165 |
| Khởi động bộ quản lý giọng nói | `STARTING_VOICE_MANAGER` → `voiceManager.begin(...)` | 2194, 2216 |
| Chạy bình thường | `RUNNING_SESSION` | 2254 |

**Phía gateway: khai báo đường dẫn** – `gateway/src/voice_gateway/api/app.py:177–196`

```python
async def websocket_endpoint(websocket: WebSocket) -> None:
    await voice_websocket_endpoint(websocket, services=get_api_services(app))

app.add_api_websocket_route(active_settings.websocket_endpoint,   # "/ws/voice"
                            websocket_endpoint, ...)
```

**Xác thực token** – `gateway/src/voice_gateway/api/websocket.py:97–140`

```python
def authenticate_bearer_header(authorization_header, *, token_enabled, expected_token):
    if not token_enabled:                                   # chỉ khi cấu hình tắt xác thực
        return WebSocketAuthenticationResult(authenticated=True, reason=REASON_AUTHENTICATION_DISABLED)
    if not isinstance(expected_token, str) or not expected_token.strip():
        return _reject("server_token_unavailable")
    if not isinstance(authorization_header, str) or not authorization_header.strip():
        return _reject("authorization_header_missing")
    parts = authorization_header.split()
    if len(parts) != 2:
        return _reject("authorization_header_invalid")
    scheme, supplied_token = parts
    if scheme.casefold() != BEARER_SCHEME:                  # "bearer"
        return _reject("authorization_scheme_invalid")
    authenticated = hmac.compare_digest(                    # so sánh thời gian hằng số
        hashlib.sha256(supplied_token.encode("utf-8")).digest(),
        hashlib.sha256(expected_token.strip().encode("utf-8")).digest(),
    )
    if not authenticated:
        return _reject("authorization_token_invalid")
    return WebSocketAuthenticationResult(authenticated=True, reason=REASON_AUTHENTICATED)
```

**Vòng đời một kết nối** – `websocket.py:290–330`

```python
authentication = authenticate_bearer_header(
    websocket.headers.get(AUTHORIZATION_HEADER),
    token_enabled=services.settings.token_enabled,
    expected_token=services.settings.token,
)
if not authentication.authenticated:                       # kiểm tra TRƯỚC khi accept
    LOGGER.warning("WebSocket authentication rejected: %s (client=%s)", authentication.reason, websocket.client)
    await websocket.close(code=POLICY_VIOLATION_CLOSE_CODE, reason="authentication_required")   # 1008
    return

context = services.create_connection()                     # ngữ cảnh riêng của phiên
handler = WebSocketVoiceHandler(application=services.application, context=context)

await websocket.accept(subprotocol=services.settings.websocket_subprotocol)
while True:                                                # nhận liên tục cho tới khi ngắt
    event = await websocket.receive()
    if event.get(TYPE_KEY) == WEBSOCKET_DISCONNECT_TYPE:
        break
    ...
```

Kết nối **giữ suốt**, không mở lại cho mỗi câu hỏi. Đang chạy mà mất gateway quá **90 s** (`GATEWAY_LOST_RESTART_MS`, `network_config.h:1032`; kiểm tra ở `.ino:1993–2009`) thì thiết bị tự khởi động lại để tìm lại gateway.

### ③ Vì sao / Nếu không

- **Vì sao WebSocket:** không phải bắt tay lại mỗi lượt hỏi; âm thanh gửi thành nhiều khung nhị phân trên một kết nối; kết quả trả về ngay trên kết nối đó, thiết bị không phải hỏi lại liên tục.
- **Nếu không có token:** máy bất kỳ trong mạng Wi‑Fi có thể kết nối, đọc đơn hàng, tồn kho hoặc gửi lệnh ghi. Token là lớp bảo vệ đầu tiên; lớp thứ hai là phân quyền và xác nhận trước khi ghi (Bài 7).
- **Vì sao băm SHA-256 trước `compare_digest`:** `compare_digest` chỉ chạy thời gian hằng số khi hai chuỗi dài bằng nhau; băm đưa cả hai về 32 byte nên độ dài token thật cũng không lộ.
- **Hạn chế:** đang dùng `ws://` không mã hóa (`useTls = false`); ai nghe lén được Wi‑Fi đọc được token. Hướng phát triển: `wss://` (code đã có nhánh `beginSSL`).
- **Khác mạng thì sao:** thiết bị và laptop ở hai mạng Wi‑Fi khác nhau → không tìm được gateway → khoảng 33 s tự reset một lần (đã kiểm chứng bằng log ngày 29/11/2026, `reset_reason=SW`, `WEBSOCKET_TIMEOUT`). Vì vậy phải đưa laptop và thiết bị về cùng mạng trước khi bật.

### ④ Ghi nhớ
- Thiết bị là client, gateway là server: `ws://<IP laptop>:8000/ws/voice`, subprotocol `smart-kiosk-voice-v1`.
- WebSocket = bắt tay HTTP (101) rồi giữ một kết nối hai chiều lâu dài.
- Mỗi kết nối một phiên, ngữ cảnh riêng (`create_connection`).
- Bearer token kiểm tra **trước** `accept`; so sánh SHA-256 + `hmac.compare_digest`; sai → đóng mã 1008.
- Hạn chế: chưa mã hóa (`ws://`).

---

## 1.2. Máy trạng thái trên thiết bị

### ① Khái niệm

**Máy trạng thái hữu hạn (FSM)** gồm: tập trạng thái (mỗi lúc đúng một trạng thái), sự kiện, bảng chuyển trạng thái, hành động khi vào/ra trạng thái.

**Lập trình không chặn (non-blocking).** `loop()` lặp hàng nghìn lần mỗi giây và không được dừng chờ (`delay(5000)`), vì vẫn phải đọc micro, nút, cập nhật màn hình. FSM cho phép mỗi vòng chỉ hỏi "đang ở trạng thái nào, có gì cần làm", làm một việc nhỏ rồi trả quyền.

**Ba nguyên tắc của FSM an toàn:** chỉ cho phép bước chuyển hợp lệ; mỗi trạng thái có thời hạn; luôn có đường thoát lỗi về trạng thái ban đầu.

### ② Trong đồ án

**17 trạng thái** – `src/voice/voice_state.h:24`

```cpp
enum class VoiceState : uint8_t {
    UNINITIALIZED,        // chưa khởi tạo
    INITIALIZING,         // kiểm tra phụ thuộc, chuẩn bị tài nguyên
    IDLE,                 // trạng thái an toàn mặc định, không có yêu cầu
    READY,                // vừa nhận lần bấm nút, chuẩn bị phiên
    LISTENING,            // phát âm báo (nếu có) / chuẩn bị micro
    RECORDING,            // đang thu PCM16 từ micro
    FINALIZING_RECORDING, // hoàn tất bản ghi
    CONNECTING,           // chờ Wi-Fi hoặc WebSocket sẵn sàng
    UPLOADING,            // đang gửi âm thanh
    PROCESSING,           // chờ gateway xử lý
    COMMAND_AVAILABLE,    // có lệnh trả về
    EXECUTING_COMMAND,    // thực hiện lệnh thiết bị
    PLAYING_RESPONSE,     // phát âm báo kết quả
    CANCELLING,           // đang hủy
    RECOVERING,           // đang khôi phục sau lỗi
    COMPLETED,            // xong một lượt
    ERROR_STATE           // lỗi không cứu được
};
```

**Bộ điều phối mỗi vòng `loop()`** – `src/voice/voice_manager.cpp:1809`

```cpp
void VoiceManager::processState(uint32_t currentTimeMs) {
    switch (state_) {
        case VoiceState::INITIALIZING: processInitializingState(currentTimeMs); break;
        case VoiceState::IDLE:         processIdleState(currentTimeMs);         break;
        case VoiceState::READY:        processReadyState(currentTimeMs);        break;
        case VoiceState::LISTENING:    processListeningState(currentTimeMs);    break;
        case VoiceState::RECORDING:    processRecordingState(currentTimeMs);    break;
        case VoiceState::CONNECTING:   processConnectingState(currentTimeMs);   break;
        case VoiceState::UPLOADING:    processUploadingState(currentTimeMs);    break;
        case VoiceState::PROCESSING:   processProcessingState(currentTimeMs);   break;
        ...
    }
}
```

**Cửa duy nhất để đổi trạng thái** – `voice_manager.cpp:2550`

```cpp
bool VoiceManager::transitionTo(VoiceState nextState, VoiceManagerEvent event, uint32_t currentTimeMs) {
    if (state_ == nextState) return true;
    if (!canTransition(state_, nextState)) return false;      // 1. bước chuyển có hợp lệ?

    const VoiceState oldState = state_;
    onExitState(oldState, currentTimeMs);                     // 2. dọn trạng thái cũ (vd. dừng micro)
    previousState_ = oldState;                                // 3. nhớ trạng thái trước
    state_ = nextState;                                       // 4. ghi trạng thái mới
    stateStartedAtMs_ = currentTimeMs;                        // 5. mốc thời gian để tính timeout
    statistics_.stateTransitionCount++;                       // 6. thống kê
    applyLedState(ledStateForVoiceState(nextState));          // 7. đổi đèn LED
    onEnterState(nextState, currentTimeMs);                   // 8. chuẩn bị trạng thái mới
    ...
}
```

**Bảng chuyển hợp lệ** – `voice_manager.cpp:2643`

```cpp
bool VoiceManager::canTransition(VoiceState previousState, VoiceState nextState) const {
    // Đường thoát: vào được từ BẤT KỲ trạng thái nào
    if (nextState == VoiceState::CANCELLING ||
        nextState == VoiceState::RECOVERING ||
        nextState == VoiceState::ERROR_STATE) return true;

    switch (previousState) {
        case VoiceState::UNINITIALIZED:        return nextState == VoiceState::INITIALIZING;
        case VoiceState::INITIALIZING:         return nextState == VoiceState::IDLE;
        case VoiceState::IDLE:                 return nextState == VoiceState::READY;
        case VoiceState::READY:                return nextState == VoiceState::LISTENING;
        case VoiceState::LISTENING:            return nextState == VoiceState::RECORDING;
        case VoiceState::RECORDING:            return nextState == VoiceState::FINALIZING_RECORDING;
        case VoiceState::FINALIZING_RECORDING: return nextState == VoiceState::CONNECTING
                                                   || nextState == VoiceState::UPLOADING;
        case VoiceState::CONNECTING:           return nextState == VoiceState::UPLOADING;
        case VoiceState::UPLOADING:            return nextState == VoiceState::PROCESSING;
        case VoiceState::PROCESSING:           return nextState == VoiceState::COMMAND_AVAILABLE
                                                   || nextState == VoiceState::COMPLETED;
        case VoiceState::COMMAND_AVAILABLE:    return nextState == VoiceState::EXECUTING_COMMAND;
        case VoiceState::EXECUTING_COMMAND:    return nextState == VoiceState::PLAYING_RESPONSE
                                                   || nextState == VoiceState::COMPLETED;
        case VoiceState::PLAYING_RESPONSE:     return nextState == VoiceState::COMPLETED;
        case VoiceState::CANCELLING:
        case VoiceState::RECOVERING:           return nextState == VoiceState::COMPLETED;
        case VoiceState::COMPLETED:            return nextState == VoiceState::IDLE;
        case VoiceState::ERROR_STATE:
        default:                               return false;   // ERROR_STATE không có đường ra
    }
}
```

**Bấm nút: IDLE → READY** – `voice_manager.cpp:1281–1290`

```cpp
pttPressedAtMs_ = currentTimeMs;
transitionTo(VoiceState::READY, VoiceManagerEvent::SESSION_STARTED, currentTimeMs);
```

**Bắt đầu ghi: LISTENING → RECORDING** – `processListeningState` (1985) gọi `startRecording` (3141)

```cpp
// voice_manager.cpp: trong processListeningState
if (!pttPressed_ && !tapToTalk_) {              // chế độ giữ nút mà đã thả → bảo nói lại
    beginRecovery(VoiceStopReason::RECORDING_TOO_SHORT, VoiceError::RECORDING_TOO_SHORT,
                  VoicePrompt::PLEASE_REPEAT, currentTimeMs);
    return;
}
if (!startRecording(currentTimeMs)) { beginRecovery(... RECORDING_START_FAILED ...); return; }

// voice_manager.cpp:3141
bool VoiceManager::startRecording(uint32_t currentTimeMs) {
    audioRecorder().reset();
    audioFrontend().startListening(true);
    microphone().clearDmaBuffer();                       // bỏ dữ liệu cũ trong DMA
    const Audio::AudioRecorderResult result =
        audioRecorder().start(Audio::AudioRecorderStartMode::PUSH_TO_TALK, esp_timer_get_time());
    if (!result.isSuccess() || !audioRecorder().isRecording()) return false;
    recordingStartedAtMs_ = currentTimeMs;
    recordingAutoFinalized_ = false;
    // Bấm-một-lần: không tự dừng khi im lặng; chờ lần bấm thứ hai hoặc hết thời gian tối đa
    audioRecorder().setManualStop(tapToTalk_);
    statistics_.recordingStartCount++;
    return true;
}
```

**Bốn cách kết thúc ghi: RECORDING → FINALIZING_RECORDING**

```cpp
// (1) thả nút – voice_manager.cpp:1364–1372
if (state_ == VoiceState::RECORDING)
    transitionTo(VoiceState::FINALIZING_RECORDING, VoiceManagerEvent::PTT_RELEASED, currentTimeMs);

// (2) bấm lần hai ở chế độ bấm-một-lần – voice_manager.cpp:1293–1306 (cùng chuyển sang FINALIZING_RECORDING)

// (3) bộ ghi báo xong (VAD thấy hết tiếng) và (4) đủ 25 s – processRecordingState, dòng 2089
void VoiceManager::processRecordingState(uint32_t currentTimeMs) {
    if (audioRecorder().hasCompletedRecording()) {                                    // (3)
        recordingAutoFinalized_ = true;
        transitionTo(VoiceState::FINALIZING_RECORDING, VoiceManagerEvent::RECORDING_COMPLETED, currentTimeMs);
        return;
    }
    if (elapsedMs(currentTimeMs, recordingStartedAtMs_) >= config_.maximumRecordingDurationMs) {   // (4)
        recordingAutoFinalized_ = true;
        transitionTo(VoiceState::FINALIZING_RECORDING, VoiceManagerEvent::RECORDING_COMPLETED, currentTimeMs);
        return;
    }
    ...
}
```

**Đường thoát lỗi** – `voice_manager.cpp:3942`

```cpp
void VoiceManager::beginRecovery(VoiceStopReason stopReason, VoiceError error,
                                 VoicePrompt prompt, uint32_t currentTimeMs) {
    if (state_ == VoiceState::RECOVERING || state_ == VoiceState::ERROR_STATE) return;   // không lồng nhau
    stopReason_ = stopReason;
    error_ = error;
    pttPressed_ = false;
    stopPrompt();
    cancelRecording(currentTimeMs);          // dừng micro, bỏ bản ghi dở
    cancelNetworkRequest();                  // gửi cancel_request nếu đang gửi
    if (audioPlayer().isInitialized()) audioPlayer().cancel();
    transitionTo(VoiceState::RECOVERING, ...);   // RECOVERING → COMPLETED → IDLE
}
```

Ghi chú `[fw-fix-1]` (dòng 364): ERROR_STATE không có đường về IDLE, nên lỗi thông thường luôn đi qua RECOVERING để thiết bị tự về sẵn sàng.

**Thời hạn từng trạng thái** – `voice_state.h:436–508`

| Hằng số | Giá trị |
|---|---|
| `VOICE_READY_TIMEOUT_MS`, `VOICE_LISTENING_TIMEOUT_MS` | 5 000 ms |
| `VOICE_MINIMUM_RECORDING_MS` / `VOICE_RECORDING_TIMEOUT_MS` | 1 000 / 25 000 ms |
| `VOICE_FINALIZE_TIMEOUT_MS` | 2 000 ms |
| `VOICE_CONNECTING_TIMEOUT_MS` | 15 000 ms |
| `VOICE_UPLOAD_TIMEOUT_MS` | 30 000 ms |
| `VOICE_PROCESSING_TIMEOUT_MS` | **60 000 ms** |
| `VOICE_COMMAND_EXECUTION_TIMEOUT_MS` | 5 000 ms |
| `VOICE_PLAYBACK_TIMEOUT_MS` | 30 000 ms |
| `VOICE_CANCEL_TIMEOUT_MS` / `VOICE_RECOVERY_TIMEOUT_MS` | 5 000 / 10 000 ms |

Hết hạn → sự kiện `STATE_TIMEOUT` (dòng 1651): riêng RECORDING thì tự kết thúc ghi và gửi đi; trạng thái khác gọi `beginRecovery`.

**Hai tầng trạng thái lồng nhau**
- Tầng ngoài `RuntimePhase` (`.ino`): khởi động (mục 1.1) và tải/phát âm thanh trả lời (mục 1.5).
- Tầng trong `VoiceManager` (17 trạng thái): một lượt hỏi.
- Màn hình hiện theo cả hai: `displayStatusFromRuntime` (`.ino:1598`) – "Đang kết nối Wi‑Fi", "Đang kết nối gateway", "Đang nghe", "Đang nói"…

### ③ Vì sao / Nếu không
- **Một cửa `transitionTo`:** nếu chỗ nào cũng tự gán `state_ = ...` thì dễ quên tắt micro, quên đổi LED, quên ghi mốc thời gian làm timeout tính sai.
- **`canTransition`:** chặn sự kiện đến muộn hoặc đến hai lần. Ví dụ kết quả của lượt đã hủy về muộn khi thiết bị đã IDLE → IDLE → COMMAND_AVAILABLE không hợp lệ → bỏ qua.
- **Timeout:** laptop tắt giữa chừng thì thiết bị không kẹt mãi ở PROCESSING; sau 60 s tự báo lỗi và về sẵn sàng.
- **PROCESSING dài nhất (60 s):** laptop chạy Whisper, có khi thêm LLM và công cụ; lần đầu mô hình chưa nạp còn chậm hơn.
- **Hai tầng:** lỗi mạng lúc khởi động không lẫn với lỗi trong một lượt hỏi; tầng trong dễ kiểm thử.

### ④ Ghi nhớ
- 17 trạng thái; luồng chính IDLE → READY → LISTENING → RECORDING → FINALIZING → (CONNECTING) → UPLOADING → PROCESSING → (COMMAND/PLAYING) → COMPLETED → IDLE.
- `transitionTo` là cửa duy nhất; `canTransition` cho đường thoát từ mọi nơi, còn lại theo bảng cố định.
- 4 cách kết thúc ghi: thả nút, bấm lần hai, VAD hết tiếng, đủ 25 s.
- Mỗi trạng thái có timeout; lỗi → RECOVERING → COMPLETED → IDLE.

---

## 1.3. Các gói tin trong một lượt hỏi (giao thức)

### ① Khái niệm

**Giao thức ứng dụng** là quy ước riêng bên trên WebSocket: khung nghĩa là gì, gửi theo thứ tự nào, thiếu trường xử lý ra sao.

**Hai loại khung:** JSON điều khiển (bắt đầu, kết thúc, hủy, kết quả) và nhị phân âm thanh (không dùng Base64 vì to thêm khoảng 33% và tốn CPU).

**PCM16 mono 16 kHz:** 16 000 mẫu/s × 2 byte = **32 000 byte/s**, đúng đầu vào Whisper cần.

**Ba quy tắc tin cậy:** mã định danh yêu cầu (`request_id`, `session_id`, `request_sequence`); khai báo trước tổng byte rồi đối chiếu ở cuối; có phiên bản giao thức.

> **Quan trọng:** thiết bị **ghi trọn câu vào PSRAM trước**, sang UPLOADING mới gửi. Không gửi trong lúc đang ghi.

### ② Trong đồ án

**Tên loại gói** – `src/network/gateway_protocol.h:48–110` (thiết bị) và `gateway/src/voice_gateway/protocol/constants.py:15–49` (gateway)

```python
PROTOCOL_NAME    = "smart-kiosk-voice"
PROTOCOL_VERSION = "1.0.0"
MESSAGE_AUDIO_STREAM_BEGIN = "audio_stream_begin"   # thiết bị → gateway
MESSAGE_AUDIO_STREAM_END   = "audio_stream_end"     # thiết bị → gateway
MESSAGE_CANCEL_REQUEST     = "cancel_request"       # thiết bị → gateway
MESSAGE_PING               = "ping"                 # thiết bị → gateway
MESSAGE_FINAL_TRANSCRIPT   = "final_transcript"     # gateway → thiết bị
MESSAGE_RESULT             = "result"               # gateway → thiết bị
MESSAGE_ERROR              = "error"                # gateway → thiết bị
```

Bảng hằng số còn khai báo thêm `session_start`, `speech_start`, `tts_audio`…, nhưng trong luồng hiện tại thiết bị **chỉ thực sự gửi 4 loại**: `audio_stream_begin`, khung nhị phân, `audio_stream_end`, `cancel_request` (cùng `ping`).

**Kích thước khung** – `src/config/network_config.h`

```cpp
constexpr uint32_t STREAM_FRAME_DURATION_MS = 20;                     // dòng 338
constexpr size_t WEBSOCKET_AUDIO_CHUNK_BYTES = 1024;                  // dòng 363: mỗi khung nhị phân tối đa 1024 B
// .ino:359  config.uploadChunkByteCount = NetworkConfig::WEBSOCKET_AUDIO_CHUNK_BYTES;
```

**① Chuẩn bị gói mở luồng** – `voice_manager.cpp:3303–3357`

```cpp
bool VoiceManager::prepareAudioHeader(uint32_t currentTimeMs) {
    if (!validateRecording()) return false;
    audioHeader_.reset();
    if (!audioHeader_.setRequestId(requestId_)) return false;
    if (!audioHeader_.setSessionId(sessionId_)) return false;
    audioHeader_.requestSequence = requestSequence_;
    audioHeader_.frameSequence   = 0;
    audioHeader_.timestampMs     = currentTimeMs;
    audioHeader_.format          = VoiceNetwork::GatewayAudioFormat::PCM16_MONO;
    audioHeader_.sampleRateHz    = completedRecording_.sampleRateHz();    // 16000
    audioHeader_.channelCount    = completedRecording_.channelCount();    // 1
    audioHeader_.bitsPerSample   = completedRecording_.bitsPerSample();   // 16
    audioHeader_.totalByteCount  = completedRecording_.pcmByteCount();    // N byte sẽ gửi
    audioHeader_.finalFrame      = false;
    return audioHeader_.isValid();
}

bool VoiceManager::startUpload(uint32_t currentTimeMs) {
    if (!webSocketAudioClient().isReady()) return false;
    uploadStartedAtMs_ = currentTimeMs;
    nextUploadByteOffset_ = 0;
    uploadedByteCount_ = 0;
    uploadCompleted_ = false;
    uploadStarted_ = webSocketAudioClient().beginAudioStream(audioHeader_);   // gửi JSON audio_stream_begin
    ...
}
```

**② Gửi gói mở luồng** – `websocket_audio_client.cpp:654–692`

```cpp
bool WebSocketAudioClient::beginAudioStream(const AudioStreamHeader &header) {
    if (!isReady() || !header.isValid()) return false;
    activeHeader_ = header;
    activeSentByteCount_ = 0;
    incomingResult_ = false;
    lastResult_.reset();
    if (!sendControl(GatewayMessageType::AUDIO_STREAM_BEGIN, &activeHeader_)) {   // sendTXT JSON
        resetActiveStream();
        return false;
    }
    state_ = WebSocketAudioState::STREAMING;
    statistics_.streamCount++;
    return true;
}
```

**③ Gửi từng khung + ④ kết thúc** – `voice_manager.cpp:3404–3500`, gọi từ `processUploadingState` (2238)

```cpp
// Mỗi vòng loop() gửi MỘT khung, rồi trả quyền (không chặn)
bool VoiceManager::sendNextAudioChunk() {
    if (!uploadStarted_ || nextUploadByteOffset_ >= recordingPcmByteCount_) return false;
    const uint8_t *pcmBytes = reinterpret_cast<const uint8_t *>(completedRecording_.pcmData());  // dữ liệu trong PSRAM
    if (pcmBytes == nullptr) return false;
    const size_t remainingByteCount = recordingPcmByteCount_ - nextUploadByteOffset_;
    const size_t requestedByteCount = remainingByteCount < config_.uploadChunkByteCount
                                    ? remainingByteCount : config_.uploadChunkByteCount;   // ≤ 1024 B
    const size_t sentByteCount = webSocketAudioClient()
        .sendAudioChunk(pcmBytes + nextUploadByteOffset_, requestedByteCount);           // sendBIN
    if (sentByteCount != requestedByteCount) return false;
    nextUploadByteOffset_ += sentByteCount;
    uploadedByteCount_    += sentByteCount;
    return true;
}

bool VoiceManager::finishUpload(uint32_t currentTimeMs) {
    if (uploadedByteCount_ != recordingPcmByteCount_) return false;                       // tự kiểm tra trước
    if (webSocketAudioClient().getActiveSentByteCount() != recordingPcmByteCount_) return false;
    if (!webSocketAudioClient().endAudioStream()) return false;                           // JSON audio_stream_end
    uploadCompleted_ = true;
    return true;
}

// processUploadingState (rút gọn)
if (nextUploadByteOffset_ < recordingPcmByteCount_) {
    if (!sendNextAudioChunk()) beginRecovery(... UPLOAD_CHUNK_FAILED ...);
    return;
}
if (!uploadCompleted_) {
    if (!finishUpload(currentTimeMs)) { beginRecovery(... UPLOAD_END_FAILED ...); return; }
    transitionTo(VoiceState::PROCESSING, VoiceManagerEvent::PROCESSING_STARTED, currentTimeMs);
}
```

Trước khi gửi, `processUploadingState` còn kiểm tra Wi‑Fi (`wifiManager().isConnected()`) và WebSocket (`isReady()`); mất một trong hai thì `beginRecovery(... NETWORK_DISCONNECTED ...)`.

**Phía gateway: phân loại khung** – `gateway/src/voice_gateway/transport/websocket_handler.py:407–445`

```python
def handle_control(self, message):                       # khung JSON
    identity = extract_request_identity(message, context=self._context)
    try:
        self._validate_protocol_version(message)         # khác "1.0.0" → lỗi
        message_type = self._require_message_type(message)
        self._bind_device_if_present(message)            # gắn device_id vào phiên
        if message_type == MESSAGE_AUDIO_STREAM_BEGIN: return self._handle_stream_begin(message)
        if message_type == MESSAGE_AUDIO_STREAM_END:   return self._handle_stream_end(message)
        if message_type == MESSAGE_CANCEL_REQUEST:     return self._handle_cancel(identity)
        if message_type == MESSAGE_PING:               return self._handle_ping(identity)
        return self._error(identity, ERROR_INVALID_MESSAGE, f"Unsupported message_type: {message_type}")
    except Exception as error:
        return self._error_from_exception(error, identity, kind="control")

def handle_binary(self, payload):                        # khung nhị phân
    """Frame hợp lệ không cần acknowledgement; chỉ làm việc nhẹ."""
    identity = extract_request_identity(_NO_MESSAGE, context=self._context)
    try:
        self._context.append_audio(payload)
        return None                                      # KHÔNG trả lời từng khung
    except Exception as error:
        return self._error_from_exception(error, identity, kind="binary", payload=payload)

def _handle_stream_end(self, message):
    completed = self._context.complete_audio_stream(message)   # đối chiếu (xem dưới)
    try:
        return self._application.process_completed_stream(completed).to_dict()   # → mục 1.4
    finally:
        if self._context.is_open:
            self._context.reset_audio_stream()
```

**Kiểm tra từng khung** – `gateway/src/voice_gateway/protocol/audio_stream.py:327–356`

```python
def append_binary(self, payload):
    if not self.is_receiving:
        self._fail(ERROR_BINARY_FRAME_OUTSIDE_STREAM, "A binary audio frame was received outside an active stream")
    chunk = bytes(payload)
    if not chunk:
        self._fail(ERROR_EMPTY_BINARY_FRAME, "The binary audio frame is empty")
    metadata = self._require_metadata()
    if metadata.is_pcm16 and len(chunk) % PCM_BYTES_PER_SAMPLE != 0:     # phải chẵn byte
        self._fail(ERROR_INVALID_AUDIO, "PCM16 binary frame must contain complete 16-bit samples")
    new_byte_count = len(self._buffer) + len(chunk)
    if new_byte_count > metadata.total_byte_count:                       # không vượt khai báo
        self._fail(ERROR_AUDIO_BYTE_COUNT_EXCEEDED, "The received audio exceeds the declared size")
    if new_byte_count > self._maximum_audio_bytes:                       # không vượt giới hạn
        self._fail(ERROR_AUDIO_TOO_LARGE, "The audio payload exceeds the maximum size")
    self._buffer.extend(chunk)
    return len(self._buffer)
```

**Đối chiếu khi kết thúc** – `audio_stream.py:358–400`

```python
def complete(self, message):
    if not self.is_receiving:
        self._fail(ERROR_STREAM_NOT_ACTIVE, "No audio stream is active")
    metadata = self._require_metadata()
    self._validate_protocol_version(message)
    if self._require_string(message, FIELD_REQUEST_ID) != metadata.request_id:
        self._fail(ERROR_REQUEST_ID_MISMATCH, "The request ID does not match the active request")
    if self._require_int(message, FIELD_REQUEST_SEQUENCE, minimum=0) != metadata.request_sequence:
        self._fail(ERROR_REQUEST_SEQUENCE_MISMATCH, ...)
    if self._require_int(message, FIELD_TOTAL_BYTE_COUNT, minimum=1) != metadata.total_byte_count:
        self._fail(ERROR_AUDIO_SIZE_MISMATCH, ...)
    if self._require_int(message, FIELD_SENT_BYTE_COUNT, minimum=0) != metadata.total_byte_count:
        self._fail(ERROR_AUDIO_SIZE_MISMATCH, ...)
    if not self._require_bool(message, FIELD_FINAL_FRAME):
        self._fail(ERROR_INVALID_REQUEST, "audio_stream_end must set final_frame=true")
    if len(self._buffer) != metadata.total_byte_count:                   # số byte THẬT đã nhận
        self._fail(ERROR_AUDIO_SIZE_MISMATCH, "The received audio size does not match the declared size")
    completed = CompletedAudioStream(metadata=metadata, audio_bytes=bytes(self._buffer))
    ...
```

**Gói kết quả cuối** gồm `transcript`, `intent`/`command`, `response_text`, `audio_url`, `audio_byte_count`, `success`/`error_code` (tên trường ở `constants.py:151–175`). Âm thanh trả lời **không** nằm trong gói này mà tải bằng HTTP (mục 1.5).

**Con số:** 1 s = 32 000 B ≈ 31 khung; câu 4 s ≈ 128 KB ≈ 125 khung; tối đa 25 s = 800 000 B → phải nằm trong **PSRAM 8 MB** (SRAM chỉ khoảng 320 KB).

### ③ Vì sao / Nếu không
- **Khai báo tổng byte và đối chiếu:** Wi‑Fi rớt giữa chừng → nếu không đối chiếu, Whisper nhận nửa câu ("đánh dấu xong đơn" mất mã đơn) → có thể làm nhầm. Thiếu một byte cũng bị từ chối.
- **Không trả lời từng khung:** 125 khung mà mỗi khung chờ xác nhận thì chậm gấp nhiều lần; TCP đã bảo đảm thứ tự và không mất dữ liệu, chỉ cần kiểm tra tổng ở cuối.
- **`request_id`:** kết quả của lượt đã hủy về muộn sẽ bị nhận ra và bỏ qua; cùng với `canTransition` là hai lớp chống nhầm.
- **Hạn chế:** ghi xong mới gửi → thêm thời gian tải lên (dưới 1 s với câu 4 s). Hướng cải tiến: gửi luồng trong lúc ghi.

### ④ Ghi nhớ
- `smart-kiosk-voice` 1.0.0; JSON điều khiển + nhị phân âm thanh.
- `audio_stream_begin` → ack → khung 1024 B (mỗi vòng `loop()` một khung) → `audio_stream_end` → kết quả.
- PCM16 mono 16 kHz = 32 000 B/s; tối đa 25 s ≈ 800 KB trong PSRAM.
- Gateway kiểm tra: chẵn byte, không vượt khai báo, không vượt giới hạn, `request_id`/`request_sequence` trùng, tổng byte khớp, `final_frame=true`.

---

## 1.4. Xử lý bên trong gateway (3 tầng)

### ① Khái niệm

**Đường ống (pipeline) làm giàu dần (enrich):** tầng 1 thêm chữ và ý định, tầng 2 thêm câu trả lời, tầng 3 thêm đường dẫn âm thanh.

**Event loop và luồng phụ:** FastAPI chạy một vòng lặp sự kiện phục vụ nhiều kết nối. Whisper và Piper tính toán nặng (CPU-bound), chạy thẳng trên vòng lặp sẽ làm đứng cả gateway; nên đẩy sang luồng phụ bằng `asyncio.to_thread`.

**Semaphore:** số "chỗ" có hạn cho Whisper chạy cùng lúc, tránh tràn RAM/CPU.

**Thất bại mềm:** một tầng lỗi vẫn trả kết quả đang có kèm câu báo lỗi dễ hiểu.

### ② Trong đồ án

**Nơi nối 3 tầng** – `gateway/src/voice_gateway/api/websocket.py:215–242`

```python
message = decode_control_message(text, maximum_json_bytes=services.settings.maximum_json_bytes)

# handle_control có thể chạy STT nên phải đưa ra thread.
response = await asyncio.to_thread(handler.handle_control, message)        # TẦNG 1 (luồng phụ)

security_context = RequestSecurityContext(
    authenticated=authentication.credential_verified,                     # đã trình đúng token chưa
    device_id=context.device_id,
    connection_id=context.connection_id,
)
response = await services.response_router.enrich(response, security_context=security_context)   # TẦNG 2

if services.response_audio_router is not None:
    response = await services.response_audio_router.enrich(response)       # TẦNG 3
return response
```

### Tầng 1 – Nhận dạng và NLU luật

`gateway/src/voice_gateway/application/voice_gateway_application.py:106–180`

```python
def process_request(self, request: VoiceRequest) -> VoiceApplicationResult:
    transcription = self._transcribe(request)                      # Whisper
    if isinstance(transcription, VoiceApplicationResult):          # lỗi STT → trả lỗi luôn
        return transcription
    identity = {"request_id": request.request_id,
                "request_sequence": request.request_sequence,
                "session_id": request.session_id}
    if transcription.is_empty:                                     # không nghe được chữ nào
        response = build_empty_transcript_response(**identity, transcription=transcription)
        return self._result(request, success=False, response=response, transcription=transcription)
    try:
        nlu_result = self._intent_classifier.classify(             # NLU bằng luật
            transcription.normalized_text, request_id=request.request_id)
        response = build_final_transcript_response(**identity, transcription=transcription, nlu_result=nlu_result)
    except Exception:
        LOGGER.exception("NLU or response construction failed: ...")
        return self._error(request, ERROR_INTERNAL_SERVER, None)
    return self._result(request, success=True, response=response, transcription=transcription)

def _transcribe(self, request):
    try:
        with self._transcription_slots:                            # BoundedSemaphore (dòng 76)
            return self._speech_to_text.transcribe_bytes(
                request.audio_bytes,
                audio_format=request.audio_format,
                sample_rate_hz=request.sample_rate_hz,
                channel_count=request.channel_count,
                bits_per_sample=request.bits_per_sample,
                pcm_encoding=request.pcm_encoding)
    except InvalidAudioError as error:   return self._error(request, ERROR_INVALID_AUDIO, str(error))
    except ModelNotReadyError as error:  return self._error(request, ERROR_STT_FAILED, ... STT_NOT_READY_MESSAGE)
    except SpeechToTextError as error:   return self._error(request, ERROR_STT_FAILED, ... STT_FAILED_MESSAGE)
    except Exception:                    return self._error(request, ERROR_INTERNAL_SERVER, None)
```

**NLU luật** – `gateway/src/voice_gateway/nlu/intent_classifier.py:175–189`

```python
def classify(self, text: str, request_id=None) -> NluResult:
    match = self.matcher.match(text)                     # khớp bảng lệnh nlu/command_catalog.py
    return NluResult(
        request_id=_normalize_request_id(request_id),
        text=text,
        normalized_text=normalize_text(text),
        intent=match.intent,                             # vd. volume_up, hoặc UNKNOWN
        confidence=round(match.confidence, 4),
        command=match.command,                           # vd. VOLUME_UP, hoặc UNKNOWN
        entities=self.entity_extractor.extract(text=text, intent=match.intent),   # vd. số % âm lượng
        matched_phrase=match.matched_phrase,
        strategy=match.strategy,
    )
```

Bảng lệnh thiết bị (`nlu/command_catalog.py`): VOLUME_UP, VOLUME_DOWN, SPEAKER_OFF, SPEAKER_ON, CONFIRM, CANCEL, NEXT_ITEM, PREVIOUS_ITEM, REPEAT, HELP. Không khớp lệnh nào → UNKNOWN.

### Tầng 2 – Định tuyến và trả lời

`gateway/src/voice_gateway/application/agent_response_router.py`

```python
# dòng 55
AGENT_ERROR_SPOKEN_FALLBACK = "Tôi chưa lấy được thông tin. Vui lòng thử lại."

# dòng 85
def _requires_agent(response) -> bool:
    return response.get(FIELD_INTENT) == UNKNOWN_INTENT or response.get(FIELD_COMMAND) == UNKNOWN_COMMAND

# dòng 142
async def enrich(self, response, *, security_context=None) -> dict:
    """Thứ tự: CANCEL -> CONFIRM -> UNKNOWN routing -> giữ nguyên."""
    context = security_context if security_context is not None else RequestSecurityContext()
    if not _is_final_transcript(response):               # gói lỗi, ack… → trả nguyên
        return dict(response)
    command = response.get(FIELD_COMMAND)
    if command == COMMAND_CANCEL:                        # "hủy" → hủy thao tác ghi đang chờ
        return self._cancel_confirmation(response, context)
    if command == COMMAND_CONFIRM:                       # "xác nhận" → chạy thao tác đang chờ
        return await self._resume_confirmation(response, context)
    if not self.is_enabled or not _requires_agent(response):
        return dict(response)                            # lệnh thiết bị → trả về, thiết bị tự làm
    transcript = _text(response.get(FIELD_TRANSCRIPT))
    if transcript is None:
        return dict(response)
    try:
        agent_response = await self._request_agent_response(response, transcript, context)   # → Orchestrator
    except Exception:
        LOGGER.exception("Agent response enrichment failed")
        return _with_text(response, AGENT_ERROR_SPOKEN_FALLBACK)    # thất bại mềm
    if isinstance(agent_response, OrchestrationOutcome):
        return _apply_outcome(response, agent_response)
    ...

# dòng 198
def _is_authorized(self, response, context) -> bool:
    request = ToolAuthorizationRequest(
        request_id=response.get(FIELD_REQUEST_ID),
        session_id=response.get(FIELD_SESSION_ID),
        device_id=context.device_id,
        authenticated=context.authenticated)
    return bool(self._authorization_provider.is_authorized(request))
```

**Orchestrator** – `gateway/src/voice_gateway/orchestration/orchestrator.py:231–321`

```python
async def _run(self, user_text, execution_context, temperature, *, enforce_policy) -> OrchestrationOutcome:
    user_text = require_text(user_text, "user_text")
    # Whisper viết mã đơn nhiều kiểu ("DH 1234-5678", "đề h1, 2, 3..."): đưa về DH######## trước khi định tuyến
    user_text = normalize_spoken_order_codes(user_text)                              # dòng 250
    temperature = normalize_temperature(temperature)
    await self._load_tools()                                                         # danh sách công cụ từ Kitchen MCP
    messages = [ToolChatMessage(role="system", content=self._system_prompt),
                ToolChatMessage(role="user", content=user_text)]

    route = self._query_router.route(user_text) if enforce_policy else None          # dòng 258: LUẬT BẾP
    if route is not None:
        # Câu hỏi rõ nghĩa: bỏ qua bước Ollama chọn tool.
        response = ToolChatResponse(content="", model="deterministic-kitchen-router",
                                    tool_calls=(RequestedToolCall(name=route.tool_name, arguments=route.arguments),))
    else:
        response = await self._chat(messages, temperature)                           # gọi Ollama (LLM)

    for _ in range(self._max_tool_rounds):                                           # MAX_TOOL_ROUNDS = 1
        if not response.tool_calls:
            return _completed(response)                                              # LLM trả lời thẳng, không cần công cụ
        messages.append(ToolChatMessage(role="assistant", content=response.content, tool_calls=response.tool_calls))
        for requested_call in response.tool_calls:
            tool = await self._require_tool(requested_call.name)
            mcp_call = McpToolCall(name=requested_call.name, arguments=dict(requested_call.arguments))
            audit_id = None
            if enforce_policy:
                guard_result = self._execution_guard.preflight(                      # KIỂM TRA CHÍNH SÁCH
                    tool=tool, tool_call=mcp_call,
                    authorized=execution_context.authorized,
                    confirmation_id=execution_context.confirmation_id,
                    request_id=execution_context.request_id,
                    session_id=execution_context.session_id)
                if not guard_result.is_allowed:
                    return _policy_outcome(requested_call.name, guard_result)        # từ chối / cần xác nhận
                audit_id = guard_result.audit_id
            result = await self._execute(mcp_call, execution_context, audit=enforce_policy)   # gọi Kitchen MCP
            formatted = _format_deterministic(requested_call.name, result, route)    # mẫu câu cố định?
            if formatted is not None:
                return OrchestrationOutcome(response=formatted, policy_action=ToolPolicyAction.ALLOW,
                                            reason="completed", tool_name=requested_call.name, audit_id=audit_id)
            messages.append(ToolChatMessage(role="tool", tool_name=requested_call.name,
                                            content=_serialize_tool_result(result)))
        response = await self._chat(messages, temperature)                           # LLM tóm tắt kết quả công cụ

    if response.tool_calls:
        raise RuntimeError("maximum tool rounds exceeded")                           # không lặp vô hạn
    return _completed(response)
```

`MAX_TOOL_ROUNDS = 1` – `gateway/src/voice_gateway/api/dependencies.py:45`.

### Tầng 3 – Chữ thành giọng nói

`gateway/src/voice_gateway/application/response_audio_router.py:83–124`

```python
async def enrich(self, response) -> dict:
    """Gắn audio metadata khi response có success=True, response_text và request_id không rỗng."""
    enriched = dict(response)
    if enriched.get(FIELD_SUCCESS) is not True:
        return enriched
    response_text = _non_empty_text(enriched.get(FIELD_RESPONSE_TEXT))
    request_id = _non_empty_text(enriched.get(FIELD_REQUEST_ID))
    if response_text is None or request_id is None:
        return enriched
    tts_text = _non_empty_text(normalize_vietnamese_tts_pronunciation(response_text))   # số, mã đơn, từ nước ngoài
    if tts_text is None:
        return enriched
    try:
        synthesis = await asyncio.to_thread(self._synthesize, tts_text)                 # Piper ở luồng phụ
        audio_url = self._audio_store.store(request_id=request_id,                       # kho RAM
                                            audio_bytes=synthesis.audio_bytes,
                                            audio_format=synthesis.audio_format)
    except Exception:
        LOGGER.exception("Audio response enrichment failed: request_id=%r", request_id)
        return enriched                                       # thất bại mềm: vẫn có chữ
    enriched[FIELD_AUDIO_URL] = audio_url                     # "/audio/responses/<request_id>.wav"
    enriched[FIELD_AUDIO_FORMAT] = synthesis.audio_format     # "wav_pcm16"
    enriched[FIELD_AUDIO_BYTE_COUNT] = synthesis.audio_byte_count
    return enriched
```

### Ví dụ đi qua 3 tầng

| Câu nói | Tầng 1 | Tầng 2 | Tầng 3 |
|---|---|---|---|
| "Tăng âm lượng" | command = VOLUME_UP | lệnh thiết bị, giữ nguyên | câu ngắn (nếu có) |
| "Đơn nào đang chờ?" | UNKNOWN | luật bếp → `get_pending_orders` → mẫu câu cố định, **không dùng LLM** | đọc danh sách đơn |
| "Món nào hôm nay bán chậm nhất?" | UNKNOWN | luật không khớp → **LLM chọn công cụ** → MCP → LLM tóm tắt | đọc câu LLM viết |
| *Thật, 18:20:* "Các mồn ăn đồ uống hót nhất hiện nay" | UNKNOWN | Whisper nghe "hot" thành "hót" nên **luật không khớp** → **LLM chọn đúng `get_food_trends`** (≈ 2,1 s) → mẫu câu cố định | đọc kết quả xu hướng |

Ví dụ thật cho thấy kiến trúc lai: luật trượt thì LLM đỡ, nhưng chậm hơn khoảng 2 s. Thêm biến thể "hót" vào mẫu luật sẽ giúp câu này đi đường nhanh.

### ③ Vì sao / Nếu không
- **Luật trước LLM:** lệnh lặp lại hằng ngày cần nhanh và ổn định; luật mất vài ms, luôn cùng kết quả; LLM mất vài giây và có thể hiểu sai.
- **Hủy/xác nhận xét trước UNKNOWN:** đây là trả lời cho thao tác ghi đang chờ; đưa sang LLM có thể chạy sai công cụ.
- **Không dùng luồng phụ:** trong lúc Whisper chạy, gateway không nhận gì, ping hết hạn, thiết bị khác treo.
- **1 vòng công cụ:** mô hình nhỏ đôi khi gọi lặp; giới hạn giúp thời gian có trần.
- **Piper lỗi vẫn trả chữ:** màn hình vẫn hiện được câu trả lời.

### ④ Ghi nhớ
- 3 tầng nối ở `websocket.py:228–241`.
- Tầng 1: Whisper (semaphore) → bảng lệnh → intent/command hoặc UNKNOWN.
- Tầng 2: CANCEL → CONFIRM → UNKNOWN; Orchestrator: chuẩn hóa mã đơn → luật bếp hoặc LLM → guard → MCP → mẫu câu hoặc LLM tóm tắt; tối đa 1 vòng.
- Tầng 3: chuẩn hóa phát âm → Piper → kho RAM → `audio_url`.
- Việc nặng ở luồng phụ; mỗi tầng thất bại mềm.

---

## 1.5. Trả âm thanh và phát loa

### ① Khái niệm

**Truyền theo tham chiếu:** chữ (`response_text`, vài trăm byte) đi ngay trong gói kết quả; tiếng (WAV, hàng trăm KB) lưu tạm trên gateway, thiết bị tải về theo đường dẫn.

**WAV:** header 44 byte (`RIFF`, `WAVE`, định dạng PCM, số kênh, tần số, số bit, kích thước dữ liệu) rồi đến PCM thô.

**Lấy mẫu lại:** Piper sinh tiếng theo tần số gốc của mô hình, loa chạy I²S 16 000 Hz. Phát sai tần số thì giọng chậm và trầm. Hạ tần số phải lọc thông thấp trước để không bị méo (aliasing).

**Độ lợi theo dB và soft limiter:** tai cảm nhận âm lượng theo thang log nên mỗi nấc tăng một số dB cố định; khuếch đại quá thì cắt đỉnh (rè), soft limiter nén nhẹ phần đỉnh.

**Chân SD của MAX98357A:** tắt khi rảnh để không rè nền và tiết kiệm pin; bật lên cần vài ms để ổn định.

### ② Trong đồ án

**Gateway: Piper → lấy mẫu lại → WAV** – `gateway/src/voice_gateway/tts/piper_service.py`

```python
# dòng 113: lọc thông thấp trước khi hạ tần số
def _lowpass_before_downsampling(signal, *, source_sample_rate_hz, target_sample_rate_hz):
    """FIR cửa sổ Kaiser, pha tuyến tính. Thành phần trên Nyquist đích nếu không lọc
    sẽ bị gập thành tạp âm trong dải nghe được."""
    taps = RESAMPLE_FILTER_TAPS
    if signal.size < taps * 2:
        return signal
    cutoff = RESAMPLE_FILTER_CUTOFF_RATIO * target_sample_rate_hz / source_sample_rate_hz
    offsets = np.arange(taps, dtype=np.float64) - (taps - 1) / 2.0
    kernel = 2.0 * cutoff * np.sinc(2.0 * cutoff * offsets) * np.kaiser(taps, RESAMPLE_FILTER_KAISER_BETA)
    kernel /= kernel.sum()                                  # độ lợi một chiều = 1
    padded = np.pad(signal, taps // 2, mode="edge")
    return np.convolve(padded, kernel, mode="valid")

# dòng 253–290: tổng hợp
with self._synthesis_lock:
    source_pcm, source_sample_rate_hz = self._synthesize_pcm(voice, normalized_text)   # tần số gốc của mô hình
target_pcm = self._resample_pcm16(source_pcm,
                                  source_sample_rate_hz=source_sample_rate_hz,
                                  target_sample_rate_hz=self._target_sample_rate_hz)  # 16000
wav_bytes = self._build_wav(target_pcm, sample_rate_hz=self._target_sample_rate_hz)
return SynthesisResult(audio_bytes=wav_bytes, audio_format=WAV_PCM16_FORMAT,          # "wav_pcm16"
                       sample_rate_hz=self._target_sample_rate_hz,
                       channel_count=MONO_CHANNEL_COUNT, bits_per_sample=PCM16_BITS_PER_SAMPLE,
                       latency_ms=latency_ms)
```

**Gateway: kho lưu tạm** – `gateway/src/voice_gateway/audio_store/in_memory.py:31–36`

```python
DEFAULT_AUDIO_URL_PREFIX = "/audio/responses"
DEFAULT_MAX_ENTRIES      = 64                    # tối đa 64 file
DEFAULT_MAX_TOTAL_BYTES  = 32 * 1024 * 1024      # tối đa 32 MB
DEFAULT_TTL_SECONDS      = 300.0                 # mỗi file sống 300 s
_SAFE_REQUEST_ID = re.compile(r"[A-Za-z0-9][A-Za-z0-9._-]{0,127}")   # chặn đường dẫn kiểu "../"
```

**Gateway: cấp file** – `gateway/src/voice_gateway/api/app.py:148–172`

```python
async def audio_response_endpoint(request_id: str, request: Request) -> Response:
    current = get_api_services(app)
    authentication = authenticate_bearer_header(                 # cùng cơ chế token với WebSocket
        request.headers.get(AUTHORIZATION_HEADER),
        token_enabled=current.settings.token_enabled,
        expected_token=current.settings.token)
    if not authentication.authenticated:
        return Response(status_code=401, headers={"WWW-Authenticate": "Bearer"})
    if current.audio_store is None:
        return Response(status_code=404)
    try:
        artifact = current.audio_store.get(request_id)
    except (AudioResponseNotFoundError, TypeError, ValueError):  # không có / hết hạn / id lạ
        return Response(status_code=404)
    return Response(content=artifact.audio_bytes, status_code=200, media_type=artifact.media_type, ...)
```

**Thiết bị: nhận kết quả, hiện chữ ngay** – `voice_assistant_edge_ai.ino:575–597`

```cpp
const String &answer = command.responseText.length() > 0 ? command.responseText : command.commandText;
kitchenDisplay.setExchange(command.transcript.c_str(), answer.c_str());   // chữ lên màn hình ngay

if (command.hasAudioResponse()) {                     // nhớ thông tin để tải sau
    responseAudioUrl               = command.audioUrl;
    responseAudioFormat            = command.audioFormat;
    responseAudioExpectedByteCount = command.audioExpectedByteCount;
    responseAudioMetadataObserved  = true;
}
```

**Thiết bị: chỉ tải sau khi VoiceManager về IDLE** – `.ino:2301–2330`

```cpp
case RuntimePhase::WAITING_FOR_IDLE: {
    voiceManager.update(currentTimeMs);
    if (voiceManager.isIdle()) {
        idleAfterCompletion = true;
        if (responseAudioMetadataObserved && responseAudioUrl.length() != 0 &&
            responseAudioFormat.length() != 0 && responseAudioExpectedByteCount != 0) {
            phase = RuntimePhase::DOWNLOADING_RESPONSE_AUDIO;
            phaseStartedAtMs = currentTimeMs;
        }
        ...
```

**Thiết bị: bộ đệm PSRAM** – `.ino:1155–1210` dùng `heap_caps_malloc(..., MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT)`; không có PSRAM (`!psramFound()`) thì không cấp.

**Thiết bị: tải file** – `.ino:907–1134` (`downloadResponseAudio`), giới hạn ở `network_config.h:323–329`

```cpp
constexpr size_t   MAXIMUM_AUDIO_DOWNLOAD_BYTES = 2UL * 1024UL * 1024UL;   // 2 MB
constexpr uint32_t AUDIO_DOWNLOAD_TIMEOUT_MS    = 30000;                   // 30 s

bool downloadResponseAudio() {
    if (!wifiManager.isConnected() || !responseAudioBufferAllocated || responseAudioBuffer == nullptr ||
        responseAudioExpectedByteCount == 0 ||
        responseAudioExpectedByteCount > NetworkConfig::MAXIMUM_AUDIO_DOWNLOAD_BYTES) return false;

    String requestUrl = String(NetworkConfig::HTTP_SCHEME) + "://" + String(gatewayHost) + ":" +
                        String(gatewayPort) + responseAudioUrl;          // http://<laptop>:8000/audio/responses/<id>.wav
    String authorizationValue = String(NetworkConfig::AUTHORIZATION_PREFIX) + Secrets::GATEWAY_TOKEN;

    WiFiClient transportClient;
    HTTPClient httpClient;
    httpClient.setConnectTimeout(NetworkConfig::AUDIO_DOWNLOAD_TIMEOUT_MS);
    httpClient.setTimeout(NetworkConfig::AUDIO_DOWNLOAD_TIMEOUT_MS);
    if (!httpClient.begin(transportClient, requestUrl)) return false;
    httpClient.addHeader(NetworkConfig::HEADER_AUTHORIZATION, authorizationValue);

    const int httpStatusCode = httpClient.GET();
    if (httpStatusCode != HTTP_CODE_OK) { httpClient.end(); return false; }

    const int contentLength = httpClient.getSize();
    if (contentLength > 0 && static_cast<size_t>(contentLength) != responseAudioExpectedByteCount) {
        Serial.printf("[AUDIO_RETURN] content_length_mismatch actual=%d expected=%u\n", ...);   // KIỂM TRA LẦN 1
        httpClient.end();
        return false;
    }
    WiFiClient *responseStream = httpClient.getStreamPtr();
    responseAudioDownloadedByteCount = 0;
    while (responseAudioDownloadedByteCount < responseAudioExpectedByteCount) {
        // Giữ WebSocket được servicing trong lúc HTTPClient tải WAV theo vòng lặp blocking
        webSocketAudioClient.update(millis());
        const size_t remainingByteCount = responseAudioExpectedByteCount - responseAudioDownloadedByteCount;
        const int availableByteCount = responseStream->available();
        if (availableByteCount > 0) {
            size_t requestedByteCount = min((size_t) availableByteCount, remainingByteCount);
            responseAudioDownloadedByteCount += responseStream->readBytes(
                responseAudioBuffer + responseAudioDownloadedByteCount, requestedByteCount);   // ghi vào PSRAM
            ...
        }
        ... // có kiểm tra quá thời gian không nhận thêm dữ liệu
    }
    responseAudioDownloaded = responseAudioDownloadedByteCount == responseAudioExpectedByteCount;   // KIỂM TRA LẦN 2
    ...
}
```

**Thiết bị: kiểm tra WAV** – `src/network/audio_response_client.cpp:51–116` và `src/audio/wav_format.h:1500, 1708–1725`

```cpp
bool AudioResponseClient::loadWav(const uint8_t *source, size_t actualByteCount,
                                  size_t expectedByteCount, const char *format) {
    if (!initialized_ || buffer_ == nullptr || source == nullptr ||
        actualByteCount == 0 || expectedByteCount == 0 || format == nullptr) return false;
    if (strcmp(format, "wav_pcm16") != 0) return false;          // đúng định dạng đã hẹn
    if (actualByteCount != expectedByteCount) return false;      // đủ số byte
    if (actualByteCount > capacity_) return false;               // vừa bộ đệm
    const Audio::WavValidationResult validation =
        Audio::validateWav(source, actualByteCount, true);       // KIỂM TRA LẦN 3: header WAV
    if (!validation.isValid() || validation.expectedFileBytes != actualByteCount) return false;
    memcpy(buffer_, source, actualByteCount);
    byteCount_ = actualByteCount;
    return true;
}

// wav_format.h:1708 – requireVoicePipelineFormat = true thì bắt buộc
if (header.channelCount != AudioConfig::PCM_CHANNEL_COUNT) result.addFlag(WavValidationFlag::CHANNEL_COUNT_INVALID);  // 1 kênh
if (header.sampleRateHz != AudioConfig::SAMPLE_RATE_HZ)    result.addFlag(...);                                      // 16000 Hz
```

**Thiết bị: phát loa (không chặn)** – `.ino:2556–2700`

```cpp
case RuntimePhase::STARTING_RESPONSE_PLAYBACK: {
    if (!responseAudioValidated || !audioResponseClient.hasAudio() ||
        audioResponseClient.data() == nullptr || audioResponseClient.byteCount() == 0) {
        recoverAudioReturnFailure("AUDIO_RESPONSE_NOT_READY_FOR_PLAYBACK", currentTimeMs);
        return;
    }
    if (!responseAudioPlaybackStarted) {
        audioPlayer.reset();
        const Audio::AudioPlayerResult playbackResult =
            audioPlayer.playWav(audioResponseClient.data(), audioResponseClient.byteCount());
        if (!playbackResult.isSuccess()) {
            recoverAudioReturnFailure("AUDIO_RESPONSE_PLAYBACK_START_FAILED", currentTimeMs);
            return;
        }
        responseAudioPlaybackStarted = true;
    }
    phase = RuntimePhase::WAITING_FOR_RESPONSE_PLAYBACK;
    break;
}
case RuntimePhase::WAITING_FOR_RESPONSE_PLAYBACK: {
    // AudioPlayer tiếp tục chạy non-blocking: mỗi vòng loop() đẩy một khối ra I²S
    const Audio::AudioPlayerResult playbackResult = audioPlayer.update(currentTimeMs);
    if (playbackResult.hasError() || audioPlayer.hasError()) {
        recoverAudioReturnFailure("AUDIO_RESPONSE_PLAYBACK_FAILED", currentTimeMs);
        return;
    }
    ... // phát xong → về IDLE
}
```

**Âm lượng** – `src/audio/audio_player.cpp:1369–1390`

```cpp
int32_t AudioPlayer::gainQ8ForVolume(int32_t volumePercent) {
    if (volumePercent <= 0) return 0;
    if (volumePercent > 100) volumePercent = 100;
    // Trên 60%: mỗi 10% thêm 1,5 dB (tối đa +6 dB, soft limiter chống rè).
    // Dưới 60%: mỗi 10% bớt 3 dB để nghe rõ sự khác biệt.
    const float decibel = volumePercent >= 60 ? (volumePercent - 60) * 0.15f
                                              : (volumePercent - 60) * 0.30f;
    return static_cast<int32_t>(lroundf(256.0f * powf(10.0f, decibel / 20.0f)));   // Q8: 256 = ×1
}
```

| Âm lượng | dB so với 60% | Hệ số Q8 |
|---|---|---|
| 30% | −9 dB | ≈ 91 |
| 60% | 0 dB | 256 |
| 80% | +3 dB | ≈ 362 |
| 100% | +6 dB | ≈ 511 |

Soft limiter ở `audio_player.cpp:707–714`. Bộ khuếch đại do `src/device/amplifier_control.cpp` điều khiển chân SD, chờ `SPEAKER_STARTUP_DELAY_MS = 20` ms (`board_config.h:146`).

**Lỗi phần tiếng** – `.ino:1295–1320`

```cpp
// Audio-return xử lý sau khi VoiceManager đã về IDLE.
// Chỉ giải phóng tài nguyên audio response. Không đóng Wi-Fi, WebSocket hoặc VoiceManager.
audioPlayer.reset();
Serial.printf("[PRODUCTION_RECOVERY] scope=AUDIO_RETURN failure=\"%s\" request_sequence=%lu\n", ...);
resetCompletedSessionRuntime(currentTimeMs);
```

Trong 4 giai đoạn tải/kiểm tra/phát, màn hình hiện "Đang nói" (`.ino:1606–1610`).

**Con số:** câu trả lời 5 s ≈ 44 + 5 × 32 000 ≈ 160 KB; giới hạn 2 MB ≈ 65 s nói liên tục.

### ③ Vì sao / Nếu không
- **Chữ trước, tiếng sau:** đọc được ngay; tiếng lỗi thì chữ vẫn còn.
- **Chờ VoiceManager về IDLE rồi mới tải:** không vừa ghi vừa phát (micro thu lại tiếng loa).
- **Kiểm tra ba lần:** file thiếu do rớt mạng sẽ bị bỏ thay vì phát ra cụt hoặc rè.
- **Lấy mẫu lại trên gateway:** ESP32 không phải tốn CPU, bộ nhớ.
- **TTL 300 s, 64 file:** gateway chạy lâu không đầy RAM.
- **Token cho endpoint âm thanh:** câu trả lời có thể chứa thông tin đơn hàng, tồn kho.
- **Hạn chế:** vòng tải dùng HTTP chặn (`.ino:1036`); với file khoảng 160 KB trên Wi‑Fi tốt chỉ vài trăm ms.

### ④ Ghi nhớ
- Chữ qua WebSocket (hiện ngay); tiếng tải bằng HTTP theo `audio_url`.
- Gateway: Piper → lọc + lấy mẫu lại 16 kHz → WAV PCM16 mono → kho RAM (64 file, 32 MB, 300 s) → endpoint có token (401/404).
- Thiết bị: DOWNLOADING → VALIDATING → STARTING → WAITING_FOR_RESPONSE_PLAYBACK, chỉ sau khi VoiceManager về IDLE.
- PSRAM, tối đa 2 MB, 30 s; kiểm tra Content-Length, tổng byte, header WAV (1 kênh, 16 kHz).
- Phát không chặn; âm lượng 60% = 0 dB; soft limiter; chân SD chờ 20 ms.
- Lỗi tiếng chỉ giải phóng tài nguyên âm thanh, không rớt kết nối.

---

## 1.6. Tổng hợp sơ đồ và lưu đồ

### Sơ đồ A – Kiến trúc tổng thể các khối liên quan trợ lý giọng nói

```
┌───────────────────────── THIẾT BỊ TRỢ LÝ (ESP32-S3) ─────────────────────────┐
│  Nút bấm ──► VoiceManager (17 trạng thái) ◄── RuntimePhase (khởi động, trả tiếng)│
│  Micro INMP441 ─I²S─► Tiền xử lý + VAD ─► Bộ ghi (PSRAM)                      │
│  Loa MAX98357A ◄─I²S── AudioPlayer (âm lượng, soft limiter) ◄─ WAV (PSRAM)    │
│  Màn hình ILI9225 ◄─SPI── KitchenScreen (chữ trả lời, trạng thái)             │
│  WebSocketAudioClient ──────────┐        HTTPClient (tải WAV) ─────┐          │
│  OrderNotifier (MQTT, chuông đơn mới)                              │          │
└─────────────────────────────────┼──────────────────────────────────┼─────────┘
          ws://…:8000/ws/voice    │ (Bearer token)     http://…:8000/audio/… (token)
┌─────────────────────────────────▼──────────────────────────────────▼─────────┐
│                         VOICE GATEWAY (laptop, cổng 8000)                     │
│  WebSocket endpoint ─► Tầng 1: Faster-Whisper + NLU luật                      │
│                     ─► Tầng 2: AgentResponseRouter ─► Orchestrator            │
│                                  │ luật bếp / Ollama (qwen2.5, cổng 11434)    │
│                                  │ Execution guard (quyền, xác nhận, audit)   │
│                     ─► Tầng 3: chuẩn hóa phát âm ─► Piper ─► Kho WAV (RAM)    │
└──────────────────────────────────┬───────────────────────────────────────────┘
                                   │ MCP (Streamable HTTP)
┌──────────────────────────────────▼───────────────┐    ┌───────────────────────┐
│ KITCHEN MCP (laptop, cổng 3001) – 20 công cụ      │──► │ SMART KIOSK API (Pi,  │
│ đơn chờ, công thức, tồn kho, xu hướng món ăn…     │HTTP│ smartkiosk.local:5000)│
│ xu hướng: SQLite food_trends.db trên laptop       │    │ đơn hàng, tồn kho     │
└──────────────────────────────────────────────────┘    └───────────────────────┘
```

### Lưu đồ B – Khởi động thiết bị trợ lý (`RuntimePhase`)

```
        ┌──────────┐
        │  BẬT NGUỒN│
        └────┬─────┘
             ▼
   Khởi tạo màn hình, micro, loa, nút, âm lượng (NVS)
             ▼
   Quét sóng, chọn mạng mạnh nhất trong 2 mạng đã biết
             ▼
     ◇ Có Wi-Fi trong 30 s? ──không──► reset (WIFI_TIMEOUT) ──┐
             │ có                                            │
             ▼                                               │
   Tìm gateway: UDP có chữ ký → địa chỉ lần trước → secrets.h │
             ▼                                               │
   Mở WebSocket kèm Bearer token                              │
             ▼                                               │
     ◇ Gateway chấp nhận trong 15 s? ──không──► reset (WEBSOCKET_TIMEOUT)
             │ có                                            │
             ▼                                               ▼
   voiceManager.begin() → IDLE, màn hình "Sẵn sàng"   (khởi động lại từ đầu)
             ▼
   RUNNING_SESSION: chờ bấm nút
             │   (đang chạy mà mất gateway > 90 s → reset GATEWAY_LOST_TOO_LONG)
```

### Sơ đồ C – Máy trạng thái `VoiceManager`

```
                 ┌──────────────┐
                 │ UNINITIALIZED│
                 └──────┬───────┘
                        ▼
                 ┌──────────────┐
                 │ INITIALIZING │
                 └──────┬───────┘
                        ▼
   ┌───────────► ┌──────────────┐  bấm nút
   │             │     IDLE     │ ─────────► READY ─► LISTENING ─► RECORDING
   │             └──────────────┘                                    │
   │                    ▲             thả nút / bấm lần 2 / VAD hết tiếng / 25 s
   │                    │                                            ▼
   │             ┌──────┴───────┐                           FINALIZING_RECORDING
   │             │  COMPLETED   │                              │           │
   │             └──────▲───────┘                    (chưa nối)▼           ▼(đã nối)
   │                    │                                 CONNECTING ─► UPLOADING
   │   ┌────────────────┼───────────────────┐                              │
   │   │                │                   │                              ▼
   │ PLAYING_RESPONSE ◄─ EXECUTING_COMMAND ◄─ COMMAND_AVAILABLE ◄──── PROCESSING
   │                                                                      │
   │                                                     (không có lệnh)  │
   │                                       COMPLETED ◄────────────────────┘
   │
   │  ┌─────────────── ĐƯỜNG THOÁT (vào được từ mọi trạng thái) ───────────────┐
   └──┤ lỗi / hết giờ ─► RECOVERING ─► COMPLETED ─► IDLE                       │
      │ hủy           ─► CANCELLING ─► COMPLETED ─► IDLE                       │
      │ lỗi không cứu được ─► ERROR_STATE (không có đường ra)                  │
      └─────────────────────────────────────────────────────────────────────────┘
```

### Sơ đồ D – Trình tự gói tin một lượt hỏi

```
 Người bếp      Thiết bị ESP32                  Voice Gateway             Kitchen MCP / Pi
     │ bấm nút       │                                │                          │
     │──────────────►│ ghi âm vào PSRAM (VAD)         │                          │
     │ nói xong      │                                │                          │
     │──────────────►│ audio_stream_begin (JSON) ────►│ mở bộ đệm                │
     │               │◄──────────────── result (ack)  │                          │
     │               │ khung nhị phân 1024 B × N ────►│ nối dữ liệu, không trả lời│
     │               │ audio_stream_end (JSON) ──────►│ đối chiếu tổng byte      │
     │               │                                │ Whisper → NLU luật       │
     │               │                                │ luật bếp / LLM           │
     │               │                                │ guard ─── gọi công cụ ──►│
     │               │                                │◄──────────── kết quả ────│
     │               │                                │ mẫu câu / LLM tóm tắt    │
     │               │                                │ Piper → kho WAV          │
     │               │◄── kết quả: transcript, response_text, audio_url           │
     │◄── chữ hiện ──│ VoiceManager → COMPLETED → IDLE│                          │
     │               │ GET /audio/responses/<id>.wav ►│ kiểm tra token           │
     │               │◄────────────────── WAV 16 kHz  │                          │
     │◄── loa phát ──│ kiểm tra WAV → phát → IDLE     │                          │
```

### Lưu đồ E – Ba tầng xử lý trong gateway

```
                    audio_stream_end
                           ▼
              ◇ Tổng byte, request_id khớp? ──không──► gói lỗi về thiết bị
                           │ có
                           ▼
         [TẦNG 1] Whisper (luồng phụ, semaphore)
                           ▼
              ◇ Nghe được chữ? ──không──► "không nghe rõ"
                           │ có
                           ▼
              NLU luật: khớp bảng lệnh thiết bị
                           ▼
         [TẦNG 2]  ◇ command = CANCEL? ──có──► hủy thao tác đang chờ ─────────┐
                           │ không                                          │
                   ◇ command = CONFIRM? ──có──► chạy thao tác đang chờ ─────┤
                           │ không                                          │
                   ◇ là lệnh thiết bị? ──có──► giữ nguyên (thiết bị tự làm) ─┤
                           │ không (UNKNOWN)                                │
                           ▼                                                │
                    ORCHESTRATOR (lưu đồ F)                                 │
                           ▼                                                │
                    response_text ◄─────────────────────────────────────────┘
                           ▼
         [TẦNG 3]  ◇ success và có response_text? ──không──► gửi nguyên
                           │ có
                           ▼
              chuẩn hóa phát âm → Piper (luồng phụ) → kho WAV
                           ▼
              ◇ Piper lỗi? ──có──► gửi kết quả chỉ có chữ
                           │ không
                           ▼
              gắn audio_url, audio_format, audio_byte_count → gửi về thiết bị
```

### Lưu đồ F – Orchestrator (luật bếp, LLM, guard, MCP)

```
              câu UNKNOWN
                   ▼
     chuẩn hóa mã đơn ("đê hát 1234 5678" → DH12345678)
                   ▼
          ◇ Luật bếp khớp? ──có──► gán thẳng công cụ (không gọi LLM)
                   │ không                         │
                   ▼                               │
          Ollama: LLM chọn công cụ                 │
                   ▼                               │
          ◇ LLM có yêu cầu công cụ? ──không──► câu trả lời của LLM ──► KẾT THÚC
                   │ có                            │
                   ▼◄──────────────────────────────┘
          Execution guard: có quyền? công cụ ghi cần xác nhận? ghi audit
                   ▼
          ◇ Được phép? ──không──► "chưa được cấp quyền" / "hãy xác nhận" ──► KẾT THÚC
                   │ có
                   ▼
          gọi công cụ trên Kitchen MCP (→ Smart Kiosk API hoặc SQLite xu hướng)
                   ▼
          ◇ Công cụ có mẫu câu cố định? ──có──► câu theo mẫu ──► KẾT THÚC
                   │ không
                   ▼
          gửi kết quả công cụ cho LLM tóm tắt thành câu nói
                   ▼
          ◇ LLM lại đòi gọi công cụ? ──có──► lỗi "maximum tool rounds exceeded"
                   │ không                        (→ "Tôi chưa lấy được thông tin…")
                   ▼
              câu trả lời ──► KẾT THÚC
```

### Lưu đồ G – Trả tiếng và phát loa trên thiết bị

```
     nhận kết quả qua WebSocket
                ▼
     hiện chữ lên màn hình; có audio_url? ──không──► chờ về IDLE, xong
                │ có
                ▼
     chờ VoiceManager về IDLE
                ▼
     ◇ Kích thước ≤ 2 MB và có bộ đệm PSRAM? ──không──┐
                │ có                                   │
                ▼                                      │
     HTTP GET + Bearer token (tối đa 30 s)             │
                ▼                                      │
     ◇ HTTP 200 và Content-Length khớp? ──không───────┤
                │ có                                   │
                ▼                                      │
     đọc dần vào PSRAM (vẫn giữ WebSocket sống)        │
                ▼                                      │
     ◇ Đủ số byte? ──không─────────────────────────────┤
                │ có                                   │
                ▼                                      │
     ◇ "wav_pcm16", header hợp lệ, 1 kênh, 16 kHz? ─không┤
                │ có                                   ▼
                ▼                       recoverAudioReturnFailure:
     bật khuếch đại (chân SD, chờ 20 ms)  bỏ âm thanh, GIỮ Wi-Fi + WebSocket
                ▼                                      │
     phát không chặn (âm lượng, soft limiter)          │
                ▼                                      │
     ◇ Lỗi khi phát? ──có──────────────────────────────┘
                │ không
                ▼
     phát xong → IDLE (màn hình "Sẵn sàng")
```

### Sơ đồ H – Dòng thời gian thật (câu hỏi 18:20 ngày 29/11/2026)

```
thời gian (giây, tính từ lúc gateway nhận đủ âm thanh)
0.00        1.28                      3.38   3.54        4.60
 │ Whisper  │        LLM chọn công cụ  │ MCP │ Piper+gửi │ thiết bị bắt đầu tải WAV
 ├──────────┼──────────────────────────┼─────┼───────────┤
 │  1,28 s  │          ≈ 2,09 s        │0,16s│  ≈ 1,06 s │
```

---

## 1.7. Số liệu thật một lượt hỏi và câu hỏi ôn tập

### Số liệu thật (log gateway, 18:20 ngày 29/11/2026)

Câu nói dài 4,22 s: "Các món ăn đồ uống hot nhất hiện nay".

| Thời điểm | Khâu | Thời gian | Dòng log |
|---|---|---|---|
| 18:20:03,579 | gateway nhận đủ âm thanh, bắt đầu Whisper | — | `Processing audio with duration 00:04.224` |
| 18:20:03,587 | VAD của Whisper bỏ đoạn im lặng | bỏ 1,28 s | `VAD filter removed 00:01.280` |
| 18:20:04,860 | Whisper xong: "Các mồn ăn đồ uống hót nhất hiện nay" | 1,28 s | `latency_ms=1281` |
| 18:20:04,870 | luật không khớp → gọi Ollama | — | `POST /api/chat` |
| 18:20:06,955 | LLM chọn `get_food_trends` | ≈ 2,09 s | `tool_audit status=requested` |
| 18:20:07,115 | Kitchen MCP chạy xong | ≈ 0,16 s | `tool_audit status=executed` |
| 18:20:08,177 | thiết bị bắt đầu tải WAV | ≈ 1,06 s | `GET /audio/responses/voice-2-306891.wav 200` |

Tổng phần gateway ≈ 4,6 s (chưa tính thời gian gửi lên và phát loa). LLM là khâu chậm nhất; nếu câu khớp luật thì tổng còn khoảng 2,5 s. Đây là **một lần đo để học**; số liệu báo cáo (mục 3.6.2) đo riêng theo kế hoạch.

### Câu trả lời mẫu: "Trình bày hoạt động của trợ lý giọng nói"

> Khi người bếp bấm nút, thiết bị ESP32-S3 ghi âm qua micro I²S ở 16 kHz vào bộ nhớ PSRAM, dùng bộ phát hiện tiếng nói để tự dừng khi người dùng nói xong. Đoạn âm thanh được gửi qua kết nối WebSocket đã xác thực tới Voice Gateway trên laptop. Gateway xử lý qua ba tầng. Tầng thứ nhất dùng Whisper chuyển giọng nói thành văn bản và nhận các lệnh điều khiển thiết bị bằng luật. Tầng thứ hai định tuyến câu hỏi: câu rõ nghĩa được bộ luật gán thẳng công cụ, câu khác mới dùng mô hình ngôn ngữ Qwen2.5 để chọn công cụ; mọi công cụ đều được kiểm tra quyền trước khi gọi tới Kitchen MCP, nơi lấy dữ liệu đơn hàng và tồn kho từ hệ thống kiosk. Tầng thứ ba dùng Piper chuyển câu trả lời thành giọng nói. Thiết bị hiện chữ trả lời lên màn hình, tải file âm thanh về, kiểm tra rồi phát ra loa.

### Câu hỏi ôn tập

Mục 1.1
1. Vì sao thiết bị không mở kết nối mới cho mỗi câu hỏi?
2. Bỏ bước băm SHA-256 và so token bằng `==` thì có rủi ro gì?
3. Hai thiết bị cùng kết nối, điều gì giúp âm thanh không lẫn nhau?

Mục 1.2
4. Đang RECORDING mà gateway gửi về một kết quả, thiết bị xử lý thế nào? Hàm nào quyết định?
5. Kể 4 cách dừng ghi âm. Cách nào phụ thuộc VAD?
6. Vì sao ERROR_STATE không nối về IDLE còn lỗi thường đi qua RECOVERING?
7. Rút mạng laptop lúc PROCESSING, sau bao lâu thiết bị sẵn sàng lại?

Mục 1.3
8. Câu hỏi 3 s tạo bao nhiêu byte, khoảng bao nhiêu khung?
9. Wi‑Fi rớt sau 60 khung, gateway phát hiện thế nào, ở dòng nào?
10. Vì sao không gửi âm thanh dạng Base64 trong JSON?

Mục 1.4
11. "Giảm âm lượng" có qua LLM không? Dừng ở tầng nào, dòng nào quyết định?
12. Vì sao "đơn nào đang chờ" trả lời nhanh hơn "món nào bán chậm nhất"?
13. Trong ví dụ 18:20, vì sao câu xu hướng phải dùng LLM? Sửa thế nào để đi đường nhanh?
14. Vì sao Whisper phải chạy bằng `asyncio.to_thread`?

Mục 1.5
15. Câu trả lời 3 s có file WAV khoảng bao nhiêu byte?
16. Tải được 100 KB trong file 160 KB thì phát hiện ở bước nào, người dùng thấy và nghe gì?
17. Vì sao âm thanh trả lời phải đổi về 16 kHz, việc này làm ở đâu?
18. Âm lượng 100% là bao nhiêu dB so với 60%? Cái gì ngăn rè?

Tổng hợp
19. Kể 4 lớp kiểm tra giúp âm thanh thiếu không thành lệnh sai.
20. Kể 2 hạn chế của luồng hiện tại và hướng cải tiến (gợi ý: `ws://` chưa mã hóa; ghi xong mới gửi; tải WAV bằng vòng lặp chặn; LLM chậm).
