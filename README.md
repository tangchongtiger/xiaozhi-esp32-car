# xiaozhi-esp32 智能小车固件

基于 [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) 硬件 AI 项目，增加 OLED 猫颜文字显示 + L298N 电机控制。

## 硬件接线

### 核心设备
| 设备 | 规格 |
|------|------|
| 主控 | ESP32-S3 (Xiaozhi ESP32) |
| 显示 | OLED SSD1306 128x64, I2C 地址 0x3C |
| 电机驱动 | L298N 双路 H 桥 |
| 底盘 | 4 轮小车 (2 路电机) |

### L298N 接线 (ESP32 → L298N)
| ESP32 GPIO | L298N 引脚 | 功能 |
|-----------|-----------|------|
| GPIO 45 | ENA | 左轮 PWM 速度 |
| GPIO 21 | IN1 | 左轮方向 A |
| GPIO 14 | IN2 | 左轮方向 B |
| GPIO 46 | ENB | 右轮 PWM 速度 |
| GPIO 13 | IN3 | 右轮方向 A |
| GPIO 12 | IN4 | 右轮方向 B |

### ⚠️ 关键硬件注意事项
1. **L298N 跳线帽必须拔掉**：ENA 和 ENB 旁边各有一个短接帽，不拔则 PWM 信号无效
2. **旧线必须断开**：底盘上如有旧 Arduino 控制线接到了 GPIO 12/13/14/21/45/46，必须拔掉
3. **L298N 双电源**：5V 逻辑电从 ESP32 来，7-12V 电机电从电池来，两个都要接
4. **共地**：ESP32 GND 与 L298N GND 必须相连

### OLED 接线 (I2C)
| ESP32 GPIO | OLED 引脚 |
|-----------|-----------|
| GPIO 41 | SDA |
| GPIO 42 | SCL |
| 3.3V | VCC |
| GND | GND |

## 功能说明

### OLED 显示
- 标准表情：`neutral`, `happy`, `sad`, `angry`, `surprised`, `sleepy`, `loving`, `winking`, `cool`, `funny`, `crying`, `laughing`
- 猫模式：`orange_cat` (32x32 像素猫脸), `cat_huff` (猫吹气)
- 指令反馈：OLED 显示动作名称 + 箭头（▶前进、◀后退、↺左转、↻右转、■停止）

### 电机控制 (MCP 工具)
调用 `self.chassis.control` 工具，参数：
- `action`: `forward`, `backward`, `turn_left`, `turn_right`, `stop`
- `speed`: 0-100 (默认 50)

### 开机自检
上电后电机自动执行：**Forward(30) 持续 0.5 秒 → Stop**，同时 OLED 显示 "▶前进"。

## 固件烧录

### 首次烧录（5 个文件）
| 偏移地址 | 文件 |
|---------|------|
| 0x0 | `bootloader.bin` |
| 0x8000 | `partition-table.bin` |
| 0xd000 | `ota_data_initial.bin` |
| 0x20000 | `xiaozhi.bin` |
| 0x800000 | `generated_assets.bin` |

### 增量更新
只需烧录 `xiaozhi.bin`，保持其他分区不变：

```
esptool.py --chip esp32s3 -p COM? write_flash 0x20000 xiaozhi.bin
```

### esptool.py 全量命令
```
esptool.py --chip esp32s3 -p COM? erase_flash
esptool.py --chip esp32s3 -p COM? write_flash \
  0x0 bootloader.bin \
  0x8000 partition-table.bin \
  0xd000 ota_data_initial.bin \
  0x20000 xiaozhi.bin \
  0x800000 generated_assets.bin
```

## 源码结构

```
source/main/
├── application.cc              # 主应用（启动显示 face_smile）
├── boards/
│   ├── bread-compact-wifi/     # 当前使用的开发板配置
│   │   ├── config.h            # 引脚定义 (I2C + L298N 引脚)
│   │   ├── compact_wifi_board.cc  # MCP 工具注册 + 电机自检
│   │   └── ...
│   └── common/
│       ├── motor_controller.h  # 电机控制类 (Forward/Backward/TurnLeft/TurnRight/Stop)
│       └── mcp_server.h        # MCP Server 基类
├── display/
│   ├── oled_display.h          # OLED 显示接口
│   └── oled_display.cc         # 猫颜文字像素画 + SetEmotion
└── assets/locales/zh-CN/
    └── language.json           # 中文界面（正在醒来.../我在听～/随时待命）
```

## MCP 工具注册

小车底盘控制工具在 `compact_wifi_board.cc:InitializeTools()` 中注册：

```cpp
mcp.AddTool("self.chassis.control",
    "控制小车底盘运动...",
    PropertyList({
        Property("action", kPropertyTypeString),
        Property("speed", kPropertyTypeInteger, 50, 0, 100),
    }),
    [](const PropertyList& p) -> ReturnValue {
        MotorControl(p["action"].value<std::string>(), p["speed"].value<int>());
        return true;
    });
```

## 常见问题

### Q: OLED 显示 "前进" 但电机不转
A: 排查顺序：
1. L298N 上 ENA/ENB 跳线帽是否拔掉？
2. 旧 Arduino 线是否还在 GPIO 12/13/14/21/45/46 上？
3. L298N 电机电源是否接通（7-12V）？
4. ESP32 GND 与 L298N GND 是否共地？

### Q: AI 不调用电机工具
A: 在 xiaozhi.me 的角色设置中，在系统提示词里加上："当用户说前进/后退/左转/右转/停车时，必须调用 self.chassis.control 工具。"
