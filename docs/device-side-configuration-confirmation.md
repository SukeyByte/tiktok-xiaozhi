# 设备端配置确认 - 回答服务端工程师的3个关键问题

## 问题1：Opus解码器的采样率配置

### ✅ 设备端实现（已确认）

**代码位置**：`main/protocols/mqtt_protocol.cc:393-403` 和 `main/audio/audio_service.cc:406-419`

**关键逻辑**：

1. **从服务器Hello消息获取采样率**：
```cpp
auto audio_params = cJSON_GetObjectItem(root, "audio_params");
if (cJSON_IsObject(audio_params)) {
    auto sample_rate = cJSON_GetObjectItem(audio_params, "sample_rate");
    if (cJSON_IsNumber(sample_rate)) {
        server_sample_rate_ = sample_rate->valueint;  // 保存服务器采样率
    }
    auto frame_duration = cJSON_GetObjectItem(audio_params, "frame_duration");
    if (cJSON_IsNumber(frame_duration)) {
        server_frame_duration_ = frame_duration->valueint;
    }
}
```

2. **使用服务器采样率创建解码器**：
```cpp
// 在接收音频包时
packet->sample_rate = server_sample_rate_;  // 使用服务器采样率
packet->frame_duration = server_frame_duration_;

// 在解码时
SetDecodeSampleRate(packet->sample_rate, packet->frame_duration);

// SetDecodeSampleRate实现
void AudioService::SetDecodeSampleRate(int sample_rate, int frame_duration) {
    if (opus_decoder_->sample_rate() == sample_rate && opus_decoder_->duration_ms() == frame_duration) {
        return;  // 如果已匹配，不重新创建
    }
    
    opus_decoder_.reset();
    opus_decoder_ = std::make_unique<OpusDecoderWrapper>(sample_rate, 1, frame_duration);
    // 如果解码器采样率与设备输出采样率不同，会自动重采样
}
```

### ✅ 结论

**设备端解码器采样率与服务器端一致**

- 设备端会**自动从服务器Hello消息中读取 `audio_params.sample_rate`**
- 使用该采样率创建Opus解码器
- 如果服务器发送24000 Hz，设备端会使用24000 Hz解码器
- 如果解码器采样率与设备输出采样率不同，会自动重采样到设备输出采样率

### ⚠️ 注意事项

1. **默认值**：`protocol.h` 中 `server_sample_rate_` 的默认值是 24000，但实际值会从服务器Hello消息覆盖
2. **动态调整**：如果服务器在连接过程中改变采样率，设备端会动态重新创建解码器
3. **重采样**：如果解码器采样率（如24000）与设备输出采样率（如16000）不同，会自动重采样

---

## 问题2：AES-CTR解密流程

### ✅ 设备端实现（已确认）

**代码位置**：`main/protocols/mqtt_protocol.cc:315-330`

**关键代码**：

```cpp
// 1. 提取nonce（UDP包的前16字节）
auto nonce = (uint8_t*)data.data();  // nonce就是UDP包的前16字节

// 2. 提取加密的payload
auto encrypted = (uint8_t*)data.data() + aes_nonce_.size();  // 跳过16字节header

// 3. 使用nonce作为AES-CTR计数器进行解密
size_t decrypted_size = data.size() - aes_nonce_.size();
size_t nc_off = 0;
uint8_t stream_block[16] = {0};
int ret = mbedtls_aes_crypt_ctr(
    &aes_ctx_,                    // AES上下文
    decrypted_size,               // 解密数据长度（只解密payload）
    &nc_off,                      // 计数器偏移（从0开始）
    nonce,                        // 计数器（UDP包的前16字节header）
    stream_block,                 // 流块缓冲区
    encrypted,                    // 输入：加密的payload
    (uint8_t*)packet->payload.data()  // 输出：解密后的payload
);
```

### ✅ 结论

**设备端使用UDP包的前16字节（header）作为AES-CTR计数器**

- ✅ 使用 `data.data()` 的前16字节作为nonce（计数器）
- ✅ 只解密payload部分（`data.size() - 16` 字节）
- ✅ 使用 `mbedtls_aes_crypt_ctr` 进行CTR模式解密
- ✅ 与服务器端实现完全一致

### 📋 解密流程确认

1. **UDP包格式**：`[16字节header/nonce][N字节加密payload]`
2. **计数器来源**：UDP包的前16字节（header）
3. **解密范围**：只解密payload部分，header不参与解密
4. **字节序**：header中的多字节字段使用网络字节序（大端）

---

## 问题3：错误日志

### ✅ 设备端已实现的错误日志

#### 3.1 解密错误日志

**代码位置**：`main/protocols/mqtt_protocol.cc:326-330`

```cpp
int ret = mbedtls_aes_crypt_ctr(...);
if (ret != 0) {
    ESP_LOGE(TAG, "Failed to decrypt audio data, ret: %d, sequence: %lu, payload_len: %u, decrypted_size: %zu", 
             ret, sequence, payload_len, decrypted_size);
    return;
}
```

**日志输出示例**：
```
[ERROR] MQTT: Failed to decrypt audio data, ret: -1, sequence: 123, payload_len: 98, decrypted_size: 98
```

#### 3.2 Opus解码错误日志

**代码位置**：`main/audio/audio_service.cc:346-363`

```cpp
if (opus_decoder_->Decode(std::move(packet->payload), task->pcm)) {
    // 解码成功
} else {
    // 解码失败 - 详细错误日志
    ESP_LOGE(TAG, "Failed to decode Opus audio: timestamp=%lu, sample_rate=%d, frame_duration=%d, payload_size=%zu", 
             packet_timestamp, packet_sample_rate, packet_frame_duration, payload_size);
    
    // 输出payload前16字节的hex dump
    if (!payload_preview.empty()) {
        char hex_str[64] = {0};
        char* p = hex_str;
        for (size_t i = 0; i < payload_preview.size() && i < 16; i++) {
            p += sprintf(p, "%02x ", payload_preview[i]);
        }
        ESP_LOGE(TAG, "Opus payload preview (first %zu bytes): %s", payload_preview.size(), hex_str);
    }
    
    // 输出解码器状态
    ESP_LOGE(TAG, "Decoder state: sample_rate=%d, duration_ms=%d", 
             opus_decoder_->sample_rate(), opus_decoder_->duration_ms());
}
```

**日志输出示例**：
```
[ERROR] AudioService: Failed to decode Opus audio: timestamp=123456, sample_rate=24000, frame_duration=60, payload_size=98
[ERROR] AudioService: Opus payload preview (first 16 bytes): fc 4c 01 00 00 00 00 00 00 00 00 00 00 00 00 00
[ERROR] AudioService: Decoder state: sample_rate=24000, duration_ms=60
```

#### 3.3 数据包信息日志

**代码位置**：`main/protocols/mqtt_protocol.cc:332-337`

```cpp
// 前5个包或每100个包记录一次详细信息
static uint32_t packet_count = 0;
if (packet_count < 5 || sequence % 100 == 0) {
    ESP_LOGI(TAG, "UDP audio packet: seq=%lu, ts=%lu, ssrc=%lu, payload_len=%u, decrypted_size=%zu, sample_rate=%d, frame_duration=%d",
             sequence, timestamp, ssrc, payload_len, decrypted_size, server_sample_rate_, server_frame_duration_);
}
packet_count++;
```

**日志输出示例**：
```
[INFO] MQTT: UDP audio packet: seq=1, ts=0, ssrc=12345, payload_len=98, decrypted_size=98, sample_rate=24000, frame_duration=60
```

#### 3.4 数据包验证错误日志

**代码位置**：`main/protocols/mqtt_protocol.cc:277-304`

```cpp
// 数据包大小错误
ESP_LOGE(TAG, "Invalid audio packet size: %u (min: %zu)", data.size(), aes_nonce_.size());

// 数据包类型错误
ESP_LOGE(TAG, "Invalid audio packet type: 0x%02x (expected: 0x01)", data[0]);

// 数据包大小不匹配
ESP_LOGE(TAG, "Packet size mismatch: actual=%u, expected=%zu (nonce_size=%zu, payload_len=%u, sequence=%lu)", 
         data.size(), expected_size, aes_nonce_.size(), payload_len, sequence);

// 序列号错误
ESP_LOGW(TAG, "Received audio packet with old sequence: %lu, expected: %lu (dropped)", sequence, remote_sequence_);
ESP_LOGW(TAG, "Received audio packet with wrong sequence: %lu, expected: %lu (gap: %lu packets)", 
         sequence, remote_sequence_ + 1, sequence - remote_sequence_ - 1);
```

### ✅ 结论

**设备端已有完整的错误日志系统**

- ✅ 解密错误：记录mbedtls返回码、序列号、数据长度
- ✅ Opus解码错误：记录时间戳、采样率、帧时长、数据长度
- ✅ Payload预览：输出解密后数据的前16字节hex值
- ✅ 解码器状态：输出当前解码器的采样率和帧时长
- ✅ 数据包信息：记录序列号、时间戳、SSRC等关键信息

---

## 建议的调试步骤

### 步骤1：确认Hello消息中的采样率

**检查点**：
- 服务器Hello消息中的 `audio_params.sample_rate` 值
- 设备端日志中是否显示 `server_sample_rate_` 被正确设置

**查看日志**：
```
[INFO] MQTT: UDP audio packet: ... sample_rate=24000 ...
```

### 步骤2：确认解密是否成功

**检查点**：
- 是否有 "Failed to decrypt audio data" 错误
- 如果没有解密错误，说明解密成功

**查看日志**：
```
[ERROR] MQTT: Failed to decrypt audio data, ret: -1, ...
```

### 步骤3：确认Opus解码器配置

**检查点**：
- Opus解码错误日志中的 `sample_rate` 值
- 解码器状态中的 `sample_rate` 值
- 两者应该与服务器发送的采样率一致

**查看日志**：
```
[ERROR] AudioService: Failed to decode Opus audio: ... sample_rate=24000 ...
[ERROR] AudioService: Decoder state: sample_rate=24000, duration_ms=60
```

### 步骤4：检查解密后的数据

**检查点**：
- Opus payload preview的前几个字节
- 正确的Opus帧应该以 `0xFC` 或 `0xF8` 开头（TOC字节）

**查看日志**：
```
[ERROR] AudioService: Opus payload preview (first 16 bytes): fc 4c 01 00 ...
```

**Opus帧格式参考**：
- 第一个字节（TOC）的最高位通常是 `1`（`0x80-0xFF`）
- 如果看到 `0x00` 或随机数据，说明解密可能失败

---

## 可能的问题排查

### 问题1：采样率不匹配

**症状**：
- Opus解码失败
- 解码器状态显示错误的采样率

**解决方案**：
- 确认服务器Hello消息中的 `audio_params.sample_rate` 正确
- 确认设备端正确读取并使用了该值

### 问题2：解密失败

**症状**：
- "Failed to decrypt audio data" 错误
- Opus payload preview显示随机数据

**可能原因**：
- AES密钥不匹配
- 计数器构建方式不一致
- 字节序处理错误

**解决方案**：
- 确认服务器端使用相同的计数器构建方式（UDP包前16字节）
- 确认字节序处理一致（网络字节序/大端）

### 问题3：数据包格式错误

**症状**：
- "Packet size mismatch" 错误
- "Invalid audio packet type" 错误

**解决方案**：
- 确认UDP包格式：`[16字节header][N字节payload]`
- 确认 `payload_len` 字段与实际payload长度一致

---

## 代码引用

### 关键代码位置

1. **采样率获取**：`main/protocols/mqtt_protocol.cc:393-403`
2. **采样率使用**：`main/audio/audio_service.cc:319, 406-419`
3. **AES-CTR解密**：`main/protocols/mqtt_protocol.cc:315-330`
4. **Opus解码错误**：`main/audio/audio_service.cc:346-363`
5. **解密错误**：`main/protocols/mqtt_protocol.cc:326-330`

---

## 总结

### ✅ 已确认的设备端配置

1. **Opus解码器采样率**：✅ 自动从服务器Hello消息获取，与服务器一致
2. **AES-CTR解密流程**：✅ 使用UDP包前16字节作为计数器，与服务器一致
3. **错误日志**：✅ 完整的解密和解码错误日志，包含hex dump

### 📋 建议服务端工程师检查

1. 确认Hello消息中的 `audio_params.sample_rate` 为 24000
2. 确认服务器端使用UDP包前16字节作为AES-CTR计数器
3. 查看设备端日志，确认是否有解密或解码错误
4. 如果解密成功但解码失败，检查Opus payload preview的hex值

### 🔍 如果问题仍然存在

请提供：
1. 设备端完整的错误日志
2. Hello消息中的 `audio_params` 内容
3. 服务器端发送的第一个UDP包的hex dump（前32字节）
4. 设备端Opus payload preview的hex值

这些信息可以帮助进一步定位问题。

