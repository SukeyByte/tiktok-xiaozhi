# MQTT-UDP AES-CTR 加密规范

本文档详细说明设备端的 AES-CTR 加密实现，用于与服务端对齐解密逻辑。

## 1. AES-CTR 计数器构建方式（最重要）

### 1.1 计数器（Counter/IV）结构

**计数器就是 UDP 数据包的 nonce/header 部分，共 16 字节：**

```
[0-1]   type (1 byte) + flags (1 byte)
[2-3]   payload_len (2 bytes, 网络字节序/大端)
[4-7]   ssrc (4 bytes, 网络字节序/大端)
[8-11]  timestamp (4 bytes, 网络字节序/大端)
[12-15] sequence (4 bytes, 网络字节序/大端)
```

### 1.2 计数器初始化

1. **初始 nonce 来源**：从服务器 Hello 消息的 `udp.nonce` 字段获取（16字节十六进制字符串）
2. **初始 nonce 解析**：通过 `DecodeHexString()` 转换为二进制数据
3. **序列号初始化**：`local_sequence_ = 0`，`remote_sequence_ = 0`

### 1.3 发送时计数器构建

**代码位置**：`main/protocols/mqtt_protocol.cc:206-209`

```cpp
std::string nonce(aes_nonce_);  // 复制初始nonce
*(uint16_t*)&nonce[2] = htons(packet->payload.size());  // 更新payload_len (位置2-3)
*(uint32_t*)&nonce[8] = htonl(packet->timestamp);       // 更新timestamp (位置8-11)
*(uint32_t*)&nonce[12] = htonl(++local_sequence_);      // 更新sequence (位置12-15)
```

**关键点**：
- **前 2 字节**（type + flags）：保持初始 nonce 的值不变
- **位置 2-3**：`payload_len`，使用 `htons()` 转换为网络字节序（大端）
- **位置 4-7**：`ssrc`，保持初始 nonce 的值不变
- **位置 8-11**：`timestamp`，使用 `htonl()` 转换为网络字节序（大端）
- **位置 12-15**：`sequence`，使用 `htonl()` 转换为网络字节序（大端），每次发送递增

### 1.4 接收时计数器提取

**代码位置**：`main/protocols/mqtt_protocol.cc:318`

```cpp
auto nonce = (uint8_t*)data.data();  // nonce就是UDP包的前16字节
```

**关键点**：
- 直接从 UDP 数据包的前 16 字节提取 nonce
- 这个 nonce 直接作为 AES-CTR 的计数器使用

### 1.5 字节序说明

- **所有多字节字段使用网络字节序（大端/Big-Endian）**
- `payload_len`：使用 `htons()` / `ntohs()` 转换
- `timestamp`：使用 `htonl()` / `ntohl()` 转换
- `sequence`：使用 `htonl()` / `ntohl()` 转换
- `ssrc`：使用 `ntohl()` 读取（发送时保持初始值）

## 2. 加密范围

### 2.1 加密内容

**只加密 payload（Opus 音频数据），不加密 nonce/header**

**代码位置**：`main/protocols/mqtt_protocol.cc:211-218`

```cpp
std::string encrypted;
encrypted.resize(aes_nonce_.size() + packet->payload.size());
memcpy(encrypted.data(), nonce.data(), nonce.size());  // nonce不加密，直接复制

// 只加密payload部分
mbedtls_aes_crypt_ctr(&aes_ctx_, 
    packet->payload.size(),           // 只加密payload长度
    &nc_off, 
    (uint8_t*)nonce.c_str(),          // 使用nonce作为counter
    stream_block, 
    (uint8_t*)packet->payload.data(), // 输入：明文payload
    (uint8_t*)&encrypted[nonce.size()] // 输出：密文payload
);
```

### 2.2 UDP 数据包最终格式

```
[nonce/header (16 bytes, 明文)] [encrypted_payload (payload_len bytes, 密文)]
```

## 3. Opus 编码参数

### 3.1 设备端发送参数

**代码位置**：`main/audio/audio_service.cc:39`

```cpp
opus_encoder_ = std::make_unique<OpusEncoderWrapper>(16000, 1, OPUS_FRAME_DURATION_MS);
opus_encoder_->SetComplexity(0);
```

- **采样率**：`16000 Hz`（固定）
- **声道数**：`1`（单声道）
- **帧时长**：`60 ms`（`OPUS_FRAME_DURATION_MS = 60`）
- **复杂度**：`0`（最低复杂度）

### 3.2 设备端接收参数

**代码位置**：`main/protocols/mqtt_protocol.cc:393-403`

从服务器 Hello 消息的 `audio_params` 获取：
- `sample_rate`：服务器指定的采样率（可能是 16000 或 24000）
- `frame_duration`：服务器指定的帧时长（通常是 60）

### 3.3 Hello 消息中的音频参数

**代码位置**：`main/protocols/mqtt_protocol.cc:367-371`

```cpp
cJSON_AddStringToObject(audio_params, "format", "opus");
cJSON_AddNumberToObject(audio_params, "sample_rate", 16000);
cJSON_AddNumberToObject(audio_params, "channels", 1);
cJSON_AddNumberToObject(audio_params, "frame_duration", OPUS_FRAME_DURATION_MS);
```

## 4. UDP 数据包格式确认

### 4.1 完整数据包格式

```
总长度 = 16 + payload_len 字节

[0]     type: 0x01 (1 byte, 固定值)
[1]     flags: 0x00 (1 byte, 当前未使用)
[2-3]   payload_len: Opus数据长度 (2 bytes, 网络字节序)
[4-7]   ssrc: 同步源标识符 (4 bytes, 网络字节序)
[8-11]  timestamp: 时间戳 (4 bytes, 网络字节序)
[12-15] sequence: 序列号 (4 bytes, 网络字节序)
[16...] encrypted_payload: 加密的Opus数据 (payload_len bytes)
```

### 4.2 Payload 格式

- **Payload 是纯 Opus 帧数据**，无额外包装
- 每个 UDP 包包含一个 Opus 帧
- Opus 帧是标准的 Opus 编码输出，可直接用 Opus 解码器解码

### 4.3 数据包验证

**代码位置**：`main/protocols/mqtt_protocol.cc:277-304`

设备端会验证：
1. 数据包大小 >= 16 字节（nonce 大小）
2. `type == 0x01`
3. 数据包大小 == 16 + payload_len
4. 序列号 >= 期望的序列号（防重放）

## 5. 加密密钥和 Nonce 的使用

### 5.1 密钥和 Nonce 的获取

**代码位置**：`main/protocols/mqtt_protocol.cc:413-420`

```cpp
auto key = cJSON_GetObjectItem(udp, "key")->valuestring;      // 十六进制字符串
auto nonce = cJSON_GetObjectItem(udp, "nonce")->valuestring;  // 十六进制字符串

aes_nonce_ = DecodeHexString(nonce);  // 转换为16字节二进制
mbedtls_aes_init(&aes_ctx_);
mbedtls_aes_setkey_enc(&aes_ctx_, 
    (const unsigned char*)DecodeHexString(key).c_str(), 
    128  // AES-128
);
```

### 5.2 每个连接独立

- **每个音频通道连接使用独立的 key 和 nonce**
- 在收到服务器 Hello 消息时初始化
- 连接关闭后，key 和 nonce 不再使用

### 5.3 计数器递增方式

- **计数器不是简单的递增**
- 每个数据包使用不同的 nonce：
  - 前 12 字节：保持初始 nonce 的值（type, flags, ssrc 不变）
  - 位置 2-3：更新为当前 payload_len
  - 位置 8-11：更新为当前 timestamp
  - 位置 12-15：更新为递增的 sequence

### 5.4 序列号管理

**发送端**：
- `local_sequence_` 从 0 开始，每次发送递增
- 第一个数据包的 sequence = 1（`++local_sequence_`）

**接收端**：
- `remote_sequence_` 从 0 开始
- 拒绝 sequence < remote_sequence_ 的数据包（防重放）
- 允许 sequence 跳跃（记录警告但继续处理）

## 6. 关键代码引用

### 6.1 发送加密

```206:224:main/protocols/mqtt_protocol.cc
    std::string nonce(aes_nonce_);
    *(uint16_t*)&nonce[2] = htons(packet->payload.size());
    *(uint32_t*)&nonce[8] = htonl(packet->timestamp);
    *(uint32_t*)&nonce[12] = htonl(++local_sequence_);

    std::string encrypted;
    encrypted.resize(aes_nonce_.size() + packet->payload.size());
    memcpy(encrypted.data(), nonce.data(), nonce.size());

    size_t nc_off = 0;
    uint8_t stream_block[16] = {0};
    if (mbedtls_aes_crypt_ctr(&aes_ctx_, packet->payload.size(), &nc_off, (uint8_t*)nonce.c_str(), stream_block,
        (uint8_t*)packet->payload.data(), (uint8_t*)&encrypted[nonce.size()]) != 0) {
        ESP_LOGE(TAG, "Failed to encrypt audio data");
        return false;
    }

    return udp_->Send(encrypted) > 0;
```

### 6.2 接收解密

```315:330:main/protocols/mqtt_protocol.cc
        size_t decrypted_size = data.size() - aes_nonce_.size();
        size_t nc_off = 0;
        uint8_t stream_block[16] = {0};
        auto nonce = (uint8_t*)data.data();
        auto encrypted = (uint8_t*)data.data() + aes_nonce_.size();
        auto packet = std::make_unique<AudioStreamPacket>();
        packet->sample_rate = server_sample_rate_;
        packet->frame_duration = server_frame_duration_;
        packet->timestamp = timestamp;
        packet->payload.resize(decrypted_size);
        int ret = mbedtls_aes_crypt_ctr(&aes_ctx_, decrypted_size, &nc_off, nonce, stream_block, encrypted, (uint8_t*)packet->payload.data());
        if (ret != 0) {
            ESP_LOGE(TAG, "Failed to decrypt audio data, ret: %d, sequence: %lu, payload_len: %u, decrypted_size: %zu", 
                     ret, sequence, payload_len, decrypted_size);
            return;
        }
```

## 7. 服务端解密要点

### 7.1 必须匹配的逻辑

1. **计数器构建**：必须使用相同的 nonce 布局和字节序
2. **加密范围**：只解密 payload 部分，nonce 不参与加密
3. **字节序**：所有多字节字段使用网络字节序（大端）
4. **序列号**：第一个数据包的 sequence = 1（不是 0）

### 7.2 常见错误

1. **字节序错误**：使用小端而不是大端
2. **计数器错误**：使用简单的递增而不是基于 nonce 的构建
3. **加密范围错误**：尝试解密整个数据包而不是只解密 payload
4. **序列号起始错误**：假设 sequence 从 0 开始

## 8. 调试建议

如果服务端解密失败，请检查：

1. **nonce 的前 12 字节**是否与服务器发送的初始 nonce 匹配
2. **payload_len** 是否正确解析（网络字节序）
3. **timestamp** 是否正确解析（网络字节序）
4. **sequence** 是否正确解析（网络字节序），第一个包应该是 1
5. **AES 密钥**是否正确（128位）
6. **加密范围**是否只包含 payload（不包括 nonce）

