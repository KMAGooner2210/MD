# Giao thức truyền thông trong đồ án – Lý thuyết và bản đồ

> Mục tiêu: không còn nhầm giữa HTTP, WebSocket, MQTT, UDP, MCP; biết **mỗi đường nối trong dự án dùng giao thức gì, chở cái gì, vì sao chọn nó**.
> Mọi cổng, đường dẫn, chủ đề MQTT và số dòng code trong file này đều đã dò lại trên mã nguồn hiện tại.
> Phần **gói tin thật** (curl, Wireshark, mosquitto_sub) sẽ bổ sung sau ở mục 12.
>
> Viết tắt: `VT/` = `Voice_Test/voice_assistant_edge_ai/`; `SK/` = `Smart_Kiosk_Backup/`; `KDS` = màn hình bếp (ESP32).

---

## 1. Nền tảng: gói tin đi từ máy này sang máy kia thế nào

### 1.1 Địa chỉ IP và cổng

Mỗi máy trong mạng Wi-Fi có một **địa chỉ IP** (ví dụ laptop `192.168.x.y`). Trên một máy có nhiều chương trình cùng nghe mạng, nên mỗi chương trình giữ một **cổng** (port) – một số từ 0 đến 65 535.

```text
Một điểm đầu cuối = (địa chỉ IP, cổng)
Một kết nối TCP   = (IP nguồn, cổng nguồn, IP đích, cổng đích)
```

**Các cổng trong dự án** (`SK/servers/api_server.py:829` có ghi chú bảng cổng):

| Cổng | Chương trình | Chạy trên | Giao thức |
|---|---|---|---|
| 5000 | API kiosk (Flask) | Pi | HTTP |
| 5001 | Webhook SePay (Flask) | Pi | HTTP |
| 3001 | Kitchen MCP, đường dẫn `/mcp` | Laptop | MCP trên HTTP |
| 8000 | Voice Gateway (FastAPI) | Laptop | HTTP + WebSocket |
| 40900 | Tìm gateway | Laptop | UDP |
| 11434 | Ollama | Laptop | HTTP |
| 1883 | Broker MQTT `broker.emqx.io` | Internet | MQTT trên TCP |

### 1.2 TCP và UDP – tầng giao vận

Mọi giao thức ứng dụng đều chạy trên một trong hai giao thức này.

| | TCP | UDP |
|---|---|---|
| Kết nối | Phải **bắt tay** trước (SYN → SYN-ACK → ACK) | Không có, gửi thẳng |
| Mất gói | Tự gửi lại | Mất là mất |
| Thứ tự | Đảm bảo đúng thứ tự | Không đảm bảo |
| Gửi cho cả mạng (broadcast) | Không được | **Được** |
| Dùng trong dự án | HTTP, WebSocket, MQTT, MCP | Chỉ có tìm gateway |

**Điểm mấu chốt:** muốn mở TCP thì phải biết IP của bên kia. Board lúc mới khởi động chưa biết IP laptop, nên phải dùng UDP quảng bá để hỏi trước (mục 6).

### 1.3 Các giao thức nằm ở tầng nào

```text
Tầng ứng dụng   MCP (JSON-RPC 2.0)
                  │ chạy bên trong
                HTTP        WebSocket            MQTT         "TLB-DISCOVER"
                  │           │ mở đầu bằng          │              │
                  │           │ một yêu cầu HTTP      │              │
                  │           │ "Upgrade"             │              │
Tầng giao vận   TCP ────────── TCP ────────────────── TCP           UDP
Tầng mạng       IP
Tầng liên kết   Wi-Fi (802.11)
```

Ba câu cần nhớ:
1. **HTTP, WebSocket, MQTT cùng tầng ứng dụng, cùng chạy trên TCP.** Khác nhau ở *cách hai bên nói chuyện*, không phải ở đường truyền.
2. **WebSocket sinh ra từ HTTP**: bắt đầu bằng một yêu cầu HTTP, sau đó "nâng cấp" cùng kết nối TCP ấy thành kênh hai chiều.
3. **MCP không thay thế HTTP**: tin nhắn MCP được chở bên trong HTTP.

---

## 2. Bốn câu hỏi để phân biệt mọi giao thức

| Câu hỏi | HTTP | WebSocket | MQTT | UDP tìm gateway |
|---|---|---|---|---|
| **Ai mở lời?** | Luôn là client | Client mở; sau đó **cả hai** đều gửi | Mọi bên đều là client của broker | Board gửi quảng bá |
| **Kết nối sống bao lâu?** | Một hỏi – một đáp (có thể dùng lại kết nối, nhưng mỗi yêu cầu độc lập) | **Mở lâu**, từ lúc board khởi động | **Mở lâu**, giữ bằng tin keepalive | Không có kết nối |
| **Tin đi thẳng hay qua trung gian?** | Thẳng tới server | Thẳng tới server | **Luôn qua broker**; bên gửi và bên nhận không biết nhau | Gửi cho mọi máy trong mạng LAN |
| **Server tự gửi tin được không?** | **Không**, phải chờ được hỏi | Có | Có (broker đẩy cho ai đã đăng ký) | Gateway trả lời riêng |

Từ bảng này suy ra cách chọn:
- Cần **hỏi lấy dữ liệu** → HTTP.
- Cần **trao đổi qua lại nhiều lần với một server cố định**, server cũng phải chủ động gửi → WebSocket.
- Có **sự kiện** cần **phát cho nhiều thiết bị**, không ai phải hỏi liên tục, không cần biết IP của nhau → MQTT.
- **Chưa biết địa chỉ** bên kia → UDP quảng bá.

---

## 3. HTTP

### 3.1 Bản chất

Client gửi **một yêu cầu**, server trả **một phản hồi**, xong. Server không nhớ gì giữa hai yêu cầu (**không trạng thái** – stateless), nên mỗi yêu cầu phải tự mang đủ thông tin, kể cả khoá xác thực.

### 3.2 Cấu trúc một yêu cầu và phản hồi

```text
YÊU CẦU                                     PHẢN HỒI
GET /api/orders/pending HTTP/1.1            HTTP/1.1 200 OK
Host: smartkiosk.local:5000                 Content-Type: application/json
X-API-Key: <khoá bếp>                       Content-Length: 512
                                            
(GET không có thân)                         {"success": true, "orders": [...]}
```

| Thành phần | Ý nghĩa |
|---|---|
| **Phương thức** | `GET` = đọc, không đổi dữ liệu; `POST` = gửi dữ liệu, có thể đổi trạng thái |
| **Đường dẫn** | tài nguyên muốn truy cập, ví dụ `/api/orders/pending` |
| **Header** | thông tin kèm: xác thực, kiểu dữ liệu, độ dài |
| **Mã trạng thái** | kết quả: 2xx thành công, 4xx lỗi phía client, 5xx lỗi phía server |
| **Thân** | dữ liệu, trong dự án là JSON hoặc file WAV |

### 3.3 Mã trạng thái thực sự dùng trong API kiosk (`SK/servers/api_server.py`)

| Mã | Nghĩa | Khi nào trong dự án |
|---|---|---|
| 200 | Thành công | đọc đơn, báo xong đơn thành công |
| 400 | Yêu cầu sai | thân JSON thiếu trường, sai kiểu |
| 401 | Chưa xác thực | thiếu hoặc sai `X-API-Key` (dòng 309, 336); sai mật khẩu (500) |
| 403 | Có khoá nhưng không đủ quyền | khoá bếp gọi chức năng chỉ dành cho quản trị (dòng 315) |
| 404 | Không tìm thấy | món, đơn, nguyên liệu không tồn tại |
| 405 | Sai phương thức | gọi `GET` vào đường dẫn chỉ nhận `POST` |
| 409 | Xung đột trạng thái | báo xong một đơn đã xong rồi |
| 413 / 415 | Thân quá lớn / sai kiểu dữ liệu | tải ảnh quá lớn, không gửi JSON |
| 429 | Quá nhiều yêu cầu | đăng nhập sai nhiều lần (dòng 494), gửi lại OTP quá sớm (512) |
| 500 | Lỗi server | lỗi chưa lường trước |

### 3.4 HTTP trong dự án

| Client → Server | Phương thức, đường dẫn | Xác thực | Code phía client |
|---|---|---|---|
| Kitchen MCP → API Pi | `GET /api/orders`, `/api/orders/pending`, `/api/inventory`, `/api/recipe`, `/api/menu` | `X-API-Key` | `VT/services/kitchen_mcp/src/kitchen_mcp/client.py:339` (`urlopen`) |
| KDS → API Pi | `GET /api/orders/pending`, `/api/inventory`; `POST /api/orders/done` | `X-API-Key` | `kds_firmware.ino:1432, 1684` |
| Phần mềm quản trị → API Pi | toàn bộ `/api/...` | `X-API-Key` quản trị | `SK/admin_app/admin_bridge.py:88` (`requests`) |
| SePay → Webhook Pi | `POST /sepay_webhook` | header `Authorization` khớp khoá đã cấu hình, sai → 401 | `SK/servers/webhook_server.py:89` (phía server) |
| Board → Gateway | `GET /audio/responses/{request_id}.wav` | `Authorization: Bearer <token>` | `VT/voice_assistant_edge_ai.ino:986` |
| Gateway → Ollama | `POST` (qua thư viện `ollama`) | không | `VT/gateway/.../orchestration/ollama_tool_client.py:243` |
| Gateway → Kitchen MCP | `POST http://127.0.0.1:3001/mcp` | không (chỉ nghe trên máy) | xem mục 7 |

### 3.5 Webhook – HTTP "đảo chiều"

Bình thường mình là client đi hỏi. Webhook thì **bên ngoài là client**: khi có tiền về, máy chủ SePay chủ động gửi `POST /sepay_webhook` tới Pi. Pi chỉ cần mở cổng 5001 và **SePay phải gọi tới được cổng này từ Internet**.

Lợi ích: Pi không phải hỏi ngân hàng liên tục "có tiền chưa?".

---

## 4. WebSocket

### 4.1 Bản chất

Một kết nối TCP **mở lâu**, trên đó **cả hai bên** gửi tin bất cứ lúc nào (song công – full-duplex). Mỗi tin là một **khung** (frame): khung chữ (JSON) hoặc khung nhị phân (âm thanh).

### 4.2 Bắt tay: từ HTTP nâng cấp lên WebSocket

```text
Board → Gateway   GET /ws/voice HTTP/1.1
                  Host: <IP laptop>:8000
                  Upgrade: websocket
                  Connection: Upgrade
                  Sec-WebSocket-Key: <chuỗi ngẫu nhiên>
                  Sec-WebSocket-Version: 13
                  Authorization: Bearer <GATEWAY_TOKEN>

Gateway → Board   HTTP/1.1 101 Switching Protocols
                  Upgrade: websocket
                  Connection: Upgrade
                  Sec-WebSocket-Accept: <băm SHA-1 của key + hằng số chuẩn, dạng base64>

Từ đây: cùng kết nối TCP, không còn là HTTP, chỉ còn các khung WebSocket.
```

- Mã **101** nghĩa là "đổi giao thức". Sau mã này không còn yêu cầu – phản hồi nữa.
- Token được kiểm tra **ngay lúc bắt tay** (`VT/gateway/.../api/websocket.py:110–134`), bằng so sánh thời gian hằng số trên SHA-256 của token. Sai token thì không bao giờ có kết nối.
- Board gửi header xác thực bằng `socket_.setExtraHeaders(...)` (`VT/src/network/websocket_audio_client.cpp:535`).

### 4.3 Giữ kết nối sống: ping/pong

Board bật nhịp tim (`enableHeartbeat`, `websocket_audio_client.cpp:64`): định kỳ gửi khung **ping**, gateway đáp **pong**. Không nhận được pong thì board biết kết nối đã chết, chuyển sang kết nối lại.

Đây chính là cơ chế đứng sau lỗi reset khi board và laptop khác mạng: board không mở được WebSocket trong `WEBSOCKET_TIMEOUT_MS = 15 s` nên tự khởi động lại (chu kỳ ≈ 33 s).

### 4.4 Giao thức riêng trên WebSocket: `smart-kiosk-voice` 1.0.0

WebSocket chỉ là **đường ống**; nội dung bên trong do dự án tự quy định:

```text
Board → Gateway   [chữ]     audio_stream_begin   {request_id, sample_rate_hz, channel_count,
                                                  bits_per_sample, total_byte_count, ...}
Board → Gateway   [nhị phân] 1 024 B             × 74 khung (câu 1), mỗi vòng loop() một khung
Board → Gateway   [chữ]     audio_stream_end     {request_id, tổng byte đã gửi, final_frame}
Gateway → Board   [chữ]     kết quả              {transcript, câu trả lời, audio_url, audio_byte_count, ...}
```

Đường dẫn `/ws/voice` ở `VT/gateway/.../protocol/constants.py:17`. Kiểm tra số byte xem `so_tay_cong_thuc_chuan.md`, CT-21.

### 4.5 Vì sao dùng WebSocket mà không chỉ dùng HTTP POST?

Một lần `POST` cả file âm thanh cũng gửi lên được. Đồ án chọn WebSocket vì:
1. **Kết nối mở sẵn từ lúc khởi động**: mỗi lượt hỏi không mất thời gian bắt tay TCP và xác thực lại; gateway biết board đang trực tuyến (màn hình hiện `ws=READY`).
2. **Gateway chủ động gửi được**: kết quả, lỗi giữa chừng, thông báo huỷ đều đi theo chiều gateway → board, HTTP không làm được.
3. **Gửi từng khung nhỏ**: mỗi vòng `loop()` một khung 1 024 B nên board vẫn kịp đọc nút, vẽ màn hình.

Còn **file trả lời lại tải bằng HTTP GET**, vì đó là một file trọn vẹn: có `Content-Length` để kiểm tra, có thể tải lại nếu hỏng, và board tải sau khi đã về IDLE.

---

## 5. MQTT

### 5.1 Bản chất: xuất bản – đăng ký qua broker

```text
       publish "kitchen/new_order"                       subscribe "kitchen/new_order"
Kiosk ─────────────────────────────► BROKER ─────────────► KDS (màn hình bếp)
                                     broker.emqx.io:1883 ─► Board trợ lý giọng nói
```

- **Broker** là máy chủ trung gian. Mọi bên đều chỉ mở **một** kết nối TCP tới broker.
- Bên gửi **xuất bản** (publish) vào một **chủ đề** (topic). Bên nhận **đăng ký** (subscribe) chủ đề đó.
- Bên gửi **không biết** có bao nhiêu bên nhận, ở đâu. Thêm một thiết bị nhận mới không phải sửa bên gửi.

### 5.2 Ba khái niệm dễ bị hỏi

**QoS – mức đảm bảo giao tin**

| QoS | Ý nghĩa | Hệ quả |
|---|---|---|
| 0 | Gửi tối đa một lần | có thể mất |
| **1** | **Ít nhất một lần** – gửi lại tới khi được xác nhận | **có thể trùng** |
| 2 | Đúng một lần | chậm nhất, bắt tay 4 bước |

Dự án dùng **QoS 1** (`bridge.py:867, 981`; `webhook_server.py:59`; board `order_notifier.cpp:62`). Vì QoS 1 có thể giao trùng, board trợ lý **bỏ qua tin trùng mã đơn vừa báo** (`order_notifier.cpp:95`).

**Retain – giữ tin cuối cùng**

Broker giữ lại tin cuối của chủ đề; thiết bị đăng ký **sau** vẫn nhận ngay tin đó.

| Chủ đề | Retain | Vì sao |
|---|---|---|
| `kitchen/inventory` | **có** | đây là *trạng thái* kho; KDS bật lên là phải biết ngay kho hiện tại |
| `kitchen/new_order` | không | đây là *sự kiện*; bật máy sau mà nhận lại đơn cũ là sai |
| `kitchen/order_done` | không | sự kiện tức thời; KDS vẫn tự đồng bộ qua HTTP 30 s/lần (`api_server.py:136`) |

**Keepalive** – client định kỳ gửi tin PING tới broker để broker biết nó còn sống; quá hạn thì broker coi là mất kết nối.

### 5.3 Các chủ đề trong dự án

| Chủ đề | Ai xuất bản | Ai đăng ký | Nội dung |
|---|---|---|---|
| `payment/success` | Webhook (`webhook_server.py:29, 59`) | Kiosk (`bridge.py:249`) | đã nhận tiền cho mã đơn |
| `kitchen/new_order` | Kiosk (`bridge.py:981`) | KDS (`kds_firmware.ino:30`), board trợ lý (`order_notify_config.h:29`) | đơn mới đã thanh toán |
| `kitchen/inventory` | Kiosk (`bridge.py:867`), API (`api_server.py:124`) | KDS | tồn kho |
| `kitchen/order_done` | API (`api_server.py:141`) | KDS | đơn đã làm xong |

### 5.4 An toàn: chữ ký có, giấu nội dung không

Mọi tin được bọc trong phong bì `{"v": 2, "sig": <HMAC-SHA256>, "payload": "<JSON có ts>"}` (`SK/backend/mqtt_security.py`). Kiosk từ chối tin cũ hơn 120 s hoặc "tương lai" quá 30 s.

Nhưng broker là **công khai** và cổng 1883 **không mã hoá**:
- Chữ ký HMAC chống được **giả mạo** và **sửa tin**.
- Không chống được **nghe lén**: ai đăng ký `kitchen/#` trên `broker.emqx.io` đều đọc được nội dung đơn.

Đây là hạn chế cần nói thẳng khi bảo vệ. Hướng phát triển: broker riêng trong mạng nội bộ, hoặc MQTT qua TLS (cổng 8883) có tài khoản.

---

## 6. UDP – tìm gateway

### 6.1 Vì sao cần

Laptop đổi mạng (nhà, hotspot POCO) là đổi IP. Không muốn ghi cứng IP vào firmware, board phải **hỏi cả mạng**.

### 6.2 Trình tự (`VT/gateway/.../discovery.py:1–13`, `VT/src/network/gateway_discovery.cpp:160–163`)

```text
Board  → 255.255.255.255-kiểu-broadcast của mạng, cổng 40900:
         "TLB-DISCOVER 1 <nonce>"                     nonce = 32 hex = 128 bit ngẫu nhiên
Gateway → trả lời riêng cho IP của board:
         "TLB-GATEWAY 1 <port> <chữ ký>"
         chữ ký = HMAC-SHA256(GATEWAY_TOKEN, "TLB-GATEWAY|1|<nonce>|<port>")
Board:   kiểm chữ ký đúng → lấy IP nguồn của gói trả lời làm địa chỉ gateway
         → mở WebSocket ws://<IP đó>:<port>/ws/voice
```

- Dùng UDP vì **chỉ UDP mới gửi quảng bá được**, và lúc này chưa có ai để bắt tay TCP.
- Chữ ký gắn với **nonce mới mỗi lần**, nên máy lạ trong mạng không giả làm gateway được, cũng không dùng lại câu trả lời cũ.
- Gateway tắt xác thực token thì **không trả lời**; board dùng địa chỉ đã lưu.

---

## 7. MCP – giao thức gọi công cụ

### 7.1 Bản chất

Model Context Protocol là một **quy ước tin nhắn** để chương trình dùng LLM hỏi "có những công cụ nào" và "chạy công cụ X với tham số Y". Tin nhắn theo chuẩn **JSON-RPC 2.0**, và trong dự án được chở bằng **HTTP** (kiểu truyền `streamable-http`).

```text
Gateway → POST http://127.0.0.1:3001/mcp
          {"jsonrpc":"2.0","id":7,"method":"tools/call",
           "params":{"name":"get_product_recipe_by_name","arguments":{"product_name":"bánh mì đặc biệt"}}}
Kitchen MCP → {"jsonrpc":"2.0","id":7,"result":{...định lượng...}}
```

Hai phương thức chính: `tools/list` (liệt kê công cụ, mô tả, kiểu tham số) và `tools/call` (chạy công cụ).

### 7.2 Vị trí trong dự án

- Địa chỉ mặc định: `VT/gateway/.../config/settings.py:46` → `http://127.0.0.1:3001/mcp`.
- Kitchen MCP chạy `transport="streamable-http"`, dịch vụ systemd `kitchen-mcp`.
- Kitchen MCP **không** tự có dữ liệu bếp: nó lại là **client HTTP** của API trên Pi (mục 3.4). Riêng công cụ xu hướng đọc SQLite ngay trên laptop.

### 7.3 Vì sao tách ra MCP mà không gọi thẳng API Pi từ gateway?

- Công cụ được mô tả theo chuẩn (tên, mô tả, kiểu tham số), nên LLM (Ollama) đọc được và tự chọn.
- Gateway không cần biết chi tiết API Pi; thêm công cụ mới chỉ sửa Kitchen MCP.
- Nghe ở `127.0.0.1` – chỉ chương trình trên chính laptop gọi được, máy khác trong mạng không chạm tới.

---

## 8. Ollama – HTTP tới mô hình ngôn ngữ trên máy

Gateway gọi Ollama ở `http://127.0.0.1:11434` (`config/settings.py:440`) qua `AsyncClient.chat` của thư viện `ollama` (`ollama_tool_client.py:17, 210`): gửi câu hỏi + danh sách công cụ (lấy từ `tools/list` của MCP), nhận về tên công cụ và tham số mô hình chọn. Một hỏi, một đáp → HTTP là đủ. Mô hình chạy ngay trên laptop, không gửi câu hỏi ra Internet.

---

## 9. Bản đồ tổng thể

### 9.1 Sơ đồ

```text
                                   INTERNET
              ┌──────────────────────────────────────────────────────────┐
              │  SePay ──HTTP POST /sepay_webhook──┐                     │
              │                                    │                     │
              │        broker.emqx.io:1883 (MQTT) ◄┼──────────┐          │
              └──────────────▲─────────▲───────────┼──────▲───┼──────────┘
                             │         │           │      │   │
   ────────────── mạng Wi-Fi nội bộ (hotspot POCO) ┼──────┼───┼──────────────────
                             │         │           ▼      │   │
  ┌─────────── Pi (smartkiosk.local) ──┼──────────────────┼─┐ │
  │  Kiosk (PyQt) ──SQLite trực tiếp── │ ─ Webhook :5001  │ │ │
  │       │  pub new_order, inventory  │     pub payment/success
  │       │  sub payment/success ──────┘                  │ │ │
  │  API kiosk :5000 ── pub inventory, order_done ────────┘ │ │
  └──────▲───────────────▲──────────────────▲───────────────┘ │
         │HTTP+X-API-Key │HTTP+X-API-Key    │HTTP+X-API-Key   │ sub new_order,
         │               │                  │                 │ inventory, order_done
  ┌──────┴─────┐  ┌──────┴──────────────┐  ┌┴──────────────┐  │
  │ Quản trị   │  │ LAPTOP              │  │ KDS (ESP32)   ├──┘
  │ (laptop)   │  │ Kitchen MCP :3001 ◄─┼─ MCP/HTTP ─┐     │
  └────────────┘  │ Ollama :11434 ◄─────┼─ HTTP ─────┤     │
                  │ Voice Gateway :8000 ┼────────────┘     │
                  │   UDP :40900        │                  │
                  └───▲────▲────▲───────┘                  │
            UDP quảng bá│    │WebSocket  │HTTP GET .wav    │
                  ┌─────┴────┴───────────┴─┐               │
                  │ Board trợ lý (ESP32-S3)├───────────────┘ sub kitchen/new_order (qua broker)
                  └────────────────────────┘
```

### 9.2 Bảng đầy đủ mọi đường nối

| # | Từ → Đến | Giao thức | Cổng / đường dẫn / chủ đề | Xác thực | Chở cái gì |
|---|---|---|---|---|---|
| 1 | Board → mạng LAN | UDP quảng bá | :40900 | nonce + HMAC ở câu trả lời | "gateway ở đâu?" |
| 2 | Board ↔ Gateway | WebSocket | `ws://<IP>:8000/ws/voice` | Bearer token lúc bắt tay | âm thanh lên, kết quả về |
| 3 | Board → Gateway | HTTP GET | `/audio/responses/{id}.wav` | Bearer token | file trả lời |
| 4 | Gateway → Ollama | HTTP | `127.0.0.1:11434` | không (cục bộ) | chọn công cụ |
| 5 | Gateway → Kitchen MCP | MCP / HTTP | `127.0.0.1:3001/mcp` | không (cục bộ) | gọi công cụ |
| 6 | Kitchen MCP → API Pi | HTTP | `:5000/api/...` | `X-API-Key` | đơn, kho, công thức |
| 7 | KDS → API Pi | HTTP | `:5000/api/orders/pending`, `/inventory`, `/orders/done` | `X-API-Key` | đồng bộ, báo xong |
| 8 | Quản trị → API Pi | HTTP | `:5000/api/...` | `X-API-Key` quản trị | quản lý món, kho, báo cáo |
| 9 | SePay → Webhook | HTTP POST | `:5001/sepay_webhook` | header `Authorization` | báo tiền về |
| 10 | Webhook → Kiosk | MQTT (qua broker) | `payment/success` | HMAC v2 | xác nhận thanh toán |
| 11 | Kiosk → KDS, board | MQTT | `kitchen/new_order` | HMAC v2 | đơn mới |
| 12 | Kiosk, API → KDS | MQTT, retain | `kitchen/inventory` | HMAC v2 | tồn kho |
| 13 | API → KDS | MQTT | `kitchen/order_done` | HMAC v2 | đơn xong |
| 14 | Kiosk → CSDL | **không qua mạng** | SQLite trên Pi | – | ghi đơn, trừ kho |
| 15 | Bộ thu xu hướng → báo, YouTube | HTTP(S) | Internet | khoá YouTube API | tiêu đề bài, video |

Dòng 14 là chỗ hay bị bỏ sót: **kiosk ghi đơn thẳng vào SQLite** (`bridge.py:31`, `from backend import database`), không gọi API.

---

## 10. Theo dấu hai luồng (dạng lý thuyết, chưa có gói tin)

### 10.1 Một câu hỏi giọng nói (câu 1)

```text
[khởi động]  UDP  Board ─TLB-DISCOVER─► LAN;  Gateway ─TLB-GATEWAY + chữ ký─► Board
             WS   Board ─GET /ws/voice + Upgrade + Bearer─► Gateway ─101─► (kết nối mở sẵn)
[bấm nút]    (ghi âm vào PSRAM, không có mạng)
[gửi]        WS   audio_stream_begin → 74 khung nhị phân 1 024 B → audio_stream_end
[gateway]    (Whisper, khớp lệnh: trong laptop, không có mạng)
             (luật chọn công cụ – câu 2 thì thêm HTTP tới Ollama :11434)
             HTTP Gateway ─POST /mcp tools/call─► Kitchen MCP
             HTTP Kitchen MCP ─GET /api/recipe… + X-API-Key─► Pi :5000   (≈ 0,5 s chủ yếu ở đây)
             (Piper tạo WAV, cất vào kho RAM)
[trả về]     WS   Gateway ─kết quả + audio_url + audio_byte_count─► Board
             HTTP Board ─GET /audio/responses/voice-1-121680.wav + Bearer─► Gateway ─200 + WAV─►
[phát loa]   (không có mạng)
```

### 10.2 Một đơn hàng

```text
1. Khách chọn món trên kiosk → ghi SQLite (không qua mạng) → trạng thái PENDING
2. Kiosk hiện mã QR SePay (số tiền + mã đơn DH########) → khách quét bằng app ngân hàng
3. SePay ─HTTP POST /sepay_webhook─► Pi :5001
4. Webhook ─MQTT publish payment/success (HMAC)─► broker ─► Kiosk (đang subscribe)
5. Kiosk: kiểm chữ ký, kiểm ts → PAID, trừ kho (SQLite)
6. Kiosk ─MQTT publish kitchen/new_order─► broker ─► KDS (hiện đơn) + board trợ lý (phát tiếng chuông báo đơn mới)
   Kiosk ─MQTT publish kitchen/inventory (retain)─► broker ─► KDS
7. Đầu bếp bấm xong trên KDS ─HTTP POST /api/orders/done + X-API-Key─► Pi :5000
8. API ─MQTT publish kitchen/order_done─► broker ─► KDS gỡ thẻ đơn
   (dự phòng: KDS tự GET /api/orders/pending 30 s/lần)
```

Nhận xét: **HTTP dùng cho hành động có người chủ động làm** (quét QR → ngân hàng báo, đầu bếp bấm xong); **MQTT dùng để lan truyền sự kiện đó** tới mọi thiết bị liên quan.

---

## 11. An toàn của từng đường – đã có và còn thiếu

| Đường | Đã có | Còn thiếu |
|---|---|---|
| UDP tìm gateway | nonce 128 bit + HMAC | – |
| WebSocket, tải WAV | Bearer token, so sánh thời gian hằng số | **không mã hoá** (`ws://`, `http://`, không phải `wss://`, `https://`) |
| API Pi | `X-API-Key` hai cấp (bếp, quản trị), 401/403, giới hạn đăng nhập sai (429) | không HTTPS trong mạng nội bộ |
| MQTT | HMAC v2, cửa sổ thời gian, bỏ tin trùng | **broker công khai, không TLS** → ai cũng đọc được nội dung |
| MCP, Ollama | chỉ nghe `127.0.0.1` | – |

Câu trả lời mẫu: *"Em đã đảm bảo **xác thực** và **toàn vẹn** ở mọi đường (token, khoá API, HMAC). Phần **bảo mật nội dung** (mã hoá TLS) chưa làm do giới hạn thời gian và tài nguyên của ESP32; đây là hướng phát triển."*

---

## 12. Câu hỏi bảo vệ và trả lời mẫu

**1. Sao không dùng MQTT cho cả âm thanh?**
MQTT đi qua broker công khai trên Internet: âm thanh câu hỏi sẽ ra Internet rồi mới quay về laptop ngay cạnh, vừa chậm vừa lộ. Âm thanh 75–135 KB một câu cũng không hợp kiểu tin sự kiện nhỏ. WebSocket đi thẳng trong mạng nội bộ.

**2. Sao không dùng WebSocket thay MQTT cho đơn mới?**
Kiosk sẽ phải biết IP và giữ kết nối tới từng thiết bị (KDS, board trợ lý, sau này thêm nữa). MQTT tách rời bên gửi và bên nhận: thêm thiết bị chỉ cần đăng ký chủ đề.

**3. Sao màn hình bếp vừa nhận MQTT vừa gọi HTTP?**
MQTT để nhận **ngay** khi có sự kiện; HTTP 30 s/lần để **chắc chắn đồng bộ** nếu lỡ mất tin (mất Wi-Fi, khởi động lại). Hai cơ chế bù nhau.

**4. WebSocket có phải là HTTP không?**
Không. Nó **bắt đầu** bằng một yêu cầu HTTP `Upgrade`, server trả 101, sau đó cùng kết nối TCP chuyển sang khung WebSocket, không còn yêu cầu – phản hồi.

**5. MCP có phải giao thức mạng mới không?**
MCP là quy ước tin nhắn JSON-RPC 2.0 cho việc liệt kê và gọi công cụ. Trong đồ án nó được chở bằng HTTP tới `127.0.0.1:3001/mcp`.

**6. QoS 1 thì sao lại có tin trùng, xử lý thế nào?**
QoS 1 gửi lại tới khi nhận được xác nhận; nếu xác nhận bị mất thì tin đến hai lần. Board bỏ qua tin trùng mã đơn vừa báo; kiosk chốt đơn trong giao dịch nên không trừ kho hai lần.

**7. Retain dùng để làm gì?**
Giữ tin cuối của chủ đề trên broker. Dùng cho `kitchen/inventory` (trạng thái), không dùng cho `kitchen/new_order` (sự kiện).

**8. Sao tìm gateway phải dùng UDP?**
Chưa biết IP thì không mở được TCP; chỉ UDP gửi quảng bá cho cả mạng được.

**9. HTTP không trạng thái nghĩa là gì, ảnh hưởng gì?**
Server không nhớ client giữa các yêu cầu, nên mỗi yêu cầu phải tự mang `X-API-Key`. Lợi: server đơn giản, khởi động lại không mất phiên.

**10. 401 và 403 khác nhau thế nào?**
401: chưa chứng minh được mình là ai (thiếu/sai khoá). 403: đã biết là ai nhưng không đủ quyền (khoá bếp gọi chức năng quản trị).

---

## 13. Phần sẽ bổ sung: gói tin thật

| Giao thức | Công cụ | Sẽ ghi lại |
|---|---|---|
| HTTP | `curl -v` tới API Pi (cần bạn cho phép gọi tới Pi) | dòng yêu cầu, header, mã 200/401/403, thân JSON |
| WebSocket | Wireshark, bộ lọc `websocket` | yêu cầu `Upgrade`, phản hồi 101, các khung nhị phân 1 024 B, ping/pong |
| MQTT | `mosquitto_sub -t 'kitchen/#' -v` + đặt một đơn thử | phong bì `{"v":2,"sig":…}`, thời điểm đến, tin retain |
| UDP | Wireshark, bộ lọc `udp.port == 40900` | `TLB-DISCOVER` và câu trả lời có chữ ký |
| MCP | log của `kitchen-mcp` | `tools/list`, `tools/call` |
