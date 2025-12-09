# 设备激活码生成与激活流程文档

## 概述

本文档详细说明了ESP32设备激活码的生成时机、设备与服务器之间的数据交互，以及完整的激活流程。

## 重要说明

**设备码（激活码）不是在设备端生成的，而是由服务器生成并返回给设备的。**

## 激活码生成时机

设备在启动时会自动检查新版本并获取激活码，具体流程如下：

### 1. 设备启动流程

```
设备启动
  ↓
Application::Start()
  ↓
CheckNewVersion()
  ↓
Ota::CheckVersion() → 向服务器发送HTTP请求
  ↓
解析服务器响应
  ↓
如果包含 activation.code → 显示激活码
```

### 2. 调用时机

激活码检查在以下时机触发：

- **设备首次启动**：设备完成网络初始化后
- **设备重启后**：每次设备重启并连接网络后
- **不在WiFi配置模式下**：如果设备处于WiFi配置模式（AP模式），会跳过检查

相关代码位置：`main/application.cc:123-211`

## 设备发送给服务器的数据

### HTTP请求方法

- 如果系统信息JSON长度 > 0：使用 **POST** 方法
- 如果系统信息JSON长度 = 0：使用 **GET** 方法

### HTTP Headers

设备在请求中会发送以下HTTP头信息：

| Header名称 | 说明 | 示例值 |
|-----------|------|--------|
| `Activation-Version` | 激活协议版本 | "1" 或 "2"（取决于是否有序列号） |
| `Device-Id` | 设备MAC地址 | "aa:bb:cc:dd:ee:ff" |
| `Client-Id` | 设备UUID（唯一标识） | "550e8400-e29b-41d4-a716-446655440000" |
| `Serial-Number` | 设备序列号（可选） | 从efuse读取的32字节序列号 |
| `User-Agent` | 设备类型和版本 | "BOARD_NAME/1.0.0" |
| `Accept-Language` | 语言代码 | "zh-CN" |
| `Content-Type` | 内容类型 | "application/json" |

相关代码位置：`main/ota.cc:61-78`

### HTTP Body（POST请求时）

当使用POST方法时，设备会发送系统信息的JSON数据，包含以下字段：

```json
{
  "version": 2,
  "language": "zh-CN",
  "flash_size": 4194304,
  "minimum_free_heap_size": 123456,
  "mac_address": "aa:bb:cc:dd:ee:ff",
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "chip_model_name": "esp32s3",
  "chip_info": {
    "model": 1,
    "cores": 2,
    "revision": 0,
    "features": 0
  },
  "application": {
    "name": "my-app",
    "version": "1.0.0",
    "compile_time": "2024-01-01T00:00:00Z",
    "idf_version": "5.1.0",
    "elf_sha256": "abc123..."
  },
  "partition_table": [
    {
      "label": "app",
      "type": 1,
      "subtype": 2,
      "address": 65536,
      "size": 1048576
    }
  ],
  "ota": {
    "label": "ota_0"
  },
  "display": {
    "monochrome": false,
    "width": 240,
    "height": 320
  },
  "board": {
    // 板级特定信息
  }
}
```

相关代码位置：`main/boards/common/board.cc:70-178`

## 服务器需要返回的数据格式

### 成功响应格式

服务器应返回HTTP 200状态码，响应体为JSON格式：

```json
{
  "activation": {
    "code": "123456",
    "message": "请使用此激活码激活设备",
    "challenge": "challenge_string_for_hmac",
    "timeout_ms": 30000
  },
  "firmware": {
    "version": "1.0.1",
    "url": "http://example.com/firmware.bin",
    "force": 0
  },
  "mqtt": {
    "broker": "mqtt.example.com",
    "port": 1883,
    "username": "user",
    "password": "pass"
  },
  "websocket": {
    "url": "wss://example.com/ws"
  },
  "server_time": {
    "timestamp": 1704067200000,
    "timezone_offset": 480
  }
}
```

### activation 对象字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `code` | string | 是 | 激活码，设备会显示并语音播报此码 |
| `message` | string | 否 | 激活提示消息，会显示在设备屏幕上 |
| `challenge` | string | 否 | 激活挑战字符串，用于HMAC验证（激活协议版本2） |
| `timeout_ms` | number | 否 | 激活超时时间（毫秒），默认30000 |

### 其他可选字段

- **firmware**: 固件更新信息
- **mqtt**: MQTT配置信息
- **websocket**: WebSocket配置信息
- **server_time**: 服务器时间同步信息

相关代码位置：`main/ota.cc:127-149`

## 设备处理激活码流程

### 1. 检查激活码

设备收到服务器响应后，会检查是否包含激活码：

```cpp
if (ota.HasActivationCode()) {
    ShowActivationCode(ota.GetActivationCode(), ota.GetActivationMessage());
}
```

### 2. 显示激活码

设备会：
- 在屏幕上显示激活状态和提示消息
- 通过语音播报激活码的每一位数字
- 播放激活提示音

相关代码位置：`main/application.cc:213-241`

### 3. 激活验证（协议版本2）

如果服务器返回了 `challenge` 字段，设备会使用HMAC-SHA256算法进行激活验证：

1. 使用设备efuse中的Key0计算HMAC
2. 将challenge、序列号和HMAC结果发送到服务器的 `/activate` 端点
3. 服务器验证HMAC后返回激活结果

激活负载格式：
```json
{
  "algorithm": "hmac-sha256",
  "serial_number": "device_serial_number",
  "challenge": "challenge_string",
  "hmac": "hmac_hex_string"
}
```

相关代码位置：`main/ota.cc:415-486`

## 设备UUID生成

设备UUID在首次启动时自动生成，并保存在本地设置中：

- **生成时机**：设备首次启动时，如果设置中没有UUID则生成
- **生成方式**：使用ESP32硬件随机数生成器生成UUID v4格式
- **存储位置**：保存在 "board" 命名空间的设置中，键名为 "uuid"
- **格式**：标准UUID格式，例如：`550e8400-e29b-41d4-a716-446655440000`

相关代码位置：`main/boards/common/board.cc:15-46`

## 设备序列号

设备序列号（如果存在）从ESP32的efuse中读取：

- **读取位置**：`ESP_EFUSE_USER_DATA` 字段
- **长度**：32字节
- **用途**：用于激活协议版本2的HMAC验证
- **如果不存在**：设备使用激活协议版本1

相关代码位置：`main/ota.cc:25-38`

## 错误处理

### 网络错误

如果检查版本失败，设备会：
- 最多重试10次
- 每次重试延迟时间翻倍（初始10秒）
- 显示错误提示信息

### 激活超时

如果激活过程中服务器返回HTTP 202状态码，表示需要等待，设备会：
- 每3秒重试一次
- 最多尝试10次
- 如果10次后仍未成功，退出激活流程

## API端点

### 检查版本端点

- **URL**: 配置的OTA URL（从设置或编译配置中获取）
- **方法**: GET 或 POST
- **请求**: 包含系统信息的JSON（POST时）
- **响应**: 包含激活码等信息的JSON

### 激活端点

- **URL**: `{OTA_URL}/activate`
- **方法**: POST
- **请求**: 激活负载JSON（协议版本2）
- **响应**: 
  - 200: 激活成功
  - 202: 需要等待，继续重试
  - 其他: 激活失败

## 相关代码文件

- `main/application.cc`: 应用主流程，调用版本检查
- `main/ota.cc`: OTA和激活相关逻辑
- `main/ota.h`: OTA类定义
- `main/boards/common/board.cc`: 系统信息JSON生成
- `main/boards/common/board.h`: Board类定义

## 参考规范

OTA和激活协议规范：https://ccnphfhqs21z.feishu.cn/wiki/FjW6wZmisimNBBkov6OcmfvknVd

## 注意事项

1. **设备码由服务器生成**：设备本身不生成激活码，只负责显示和验证
2. **网络连接必需**：设备必须能够连接到配置的OTA服务器
3. **WiFi配置模式**：在WiFi配置模式下，设备会跳过版本检查
4. **激活协议版本**：根据设备是否有序列号，使用不同的激活协议版本
5. **UUID持久化**：设备UUID一旦生成就会保存，重启后不会改变









