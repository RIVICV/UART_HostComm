# STM32_UART_HostComm

**STM32 串口通信与上位机控制平台**

[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-STM32F103C8T6-orange.svg)](https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8.html)
[![IDE](https://img.shields.io/badge/IDE-Keil%20MDK%20v5-green.svg)](https://www.keil.com/)
[![HAL](https://img.shields.io/badge/HAL-STM32F1xx-brightgreen.svg)](https://github.com/STMicroelectronics/STM32CubeF1)

---

## 📋 项目简介

本项目基于 **STM32F103C8T6** 微控制器（ARM Cortex-M3），实现了一套完整的**串口通信与上位机控制**系统。通过 USART1 与上位机进行交互，支持继电器控制、PWM 亮度调节、OLED 实时显示、按键输入及蜂鸣器反馈等功能。

### 核心特性

| 功能模块 | 描述 |
|----------|------|
| **串口通信** | USART1，波特率 115200，支持命令解析与参数设置 |
| **PWM 控制** | TIM4_CH3/CH4 输出 PWM，实现呼吸灯/亮度调节 |
| **OLED 显示** | 128×32 SPI OLED，实时显示 PWM 占空比 |
| **按键输入** | 双按键（KEY1/KEY2），支持消抖处理 |
| **继电器控制** | 通过串口命令 `JDQ_ON` / `JDQ_OFF` 控制继电器吸合/释放 |
| **蜂鸣器反馈** | 按键操作与继电器动作时提供声音反馈 |
| **ADC 预留** | ADC1 (PA0) 已初始化，可扩展模拟信号采集 |

---

## 🛠 硬件平台

| 组件 | 型号 / 引脚 | 说明 |
|------|-------------|------|
| **MCU** | STM32F103C8T6 | Cortex-M3，主频 72MHz |
| **OLED** | 128×32 (SPI) | SSD1306 驱动，4 线 SPI 模式 |
| **USART1** | PA9 (TX), PA10 (RX) | 波特率 115200, 8N1 |
| **TIM4_CH3** | PB8 | PWM 输出通道 3 |
| **TIM4_CH4** | PB9 | PWM 输出通道 4 |
| **KEY1** | PB3 | 按键 1（上拉输入） |
| **KEY2** | PB4 | 按键 2（上拉输入） |
| **JDQ (继电器)** | PB5 | 继电器控制（推挽输出） |
| **BEEP (蜂鸣器)** | PB6 | 蜂鸣器控制（推挽输出） |
| **ADC1_IN0** | PA0 | ADC 模拟输入（预留） |

### OLED 引脚连接

| OLED 引脚 | MCU 引脚 | 功能 |
|-----------|----------|------|
| CS | PB12 | 片选 |
| DC | PB13 | 数据/命令选择 |
| RES | PB14 | 复位 |
| SCK | PB15 | SPI 时钟 |
| MOSI | PB16 | SPI 数据 |

---

## 📦 外设配置详情

| 外设 | 配置参数 |
|------|----------|
| **系统时钟** | HSE = 8MHz → PLL 9 倍频 → SYSCLK = 72MHz |
| **AHB** | 72MHz (HCLK = SYSCLK) |
| **APB1** | 36MHz (PCLK1 = HCLK/2) |
| **APB2** | 72MHz (PCLK2 = HCLK) |
| **USART1** | 115200 bps, 8 位数据, 1 停止位, 无校验 |
| **TIM4** | 预分频 71 → 计数时钟 1MHz, 周期 499 → PWM 频率 ≈ 2kHz |
| **ADC1** | 12 位分辨率, 通道 0, 软件触发, 采样周期 1.5 Cycles |
| **OLED** | 128×32 分辨率, 页地址模式 |

---

## 📁 工程结构

```
STM32_UART_HostComm/
├── .gitignore                      # Git 忽略文件
├── README.md                       # 项目说明文档
├── LICENSE                         # BSD-3-Clause 许可证
├── UART.ioc                        # STM32CubeMX 配置文件
│
├── Core/
│   ├── Inc/                        # 头文件
│   │   ├── main.h                  # 主程序头文件
│   │   ├── gpio.h                  # GPIO 驱动头文件
│   │   ├── usart.h                 # USART 驱动头文件
│   │   ├── tim.h                   # TIM 驱动头文件
│   │   ├── adc.h                   # ADC 驱动头文件
│   │   ├── oled.h                  # OLED 驱动头文件
│   │   └── key.h                   # 按键驱动头文件
│   │
│   └── Src/                        # 源文件
│       ├── main.c                  # 主程序入口
│       ├── gpio.c                  # GPIO 驱动实现
│       ├── usart.c                 # USART 驱动实现
│       ├── tim.c                   # TIM 驱动实现
│       ├── adc.c                   # ADC 驱动实现
│       ├── oled.c                  # OLED 驱动实现
│       ├── font.c                  # 字库数据
│       └── key.c                   # 按键驱动实现
│
├── MDK-ARM/                        # Keil 工程文件
│   ├── UART.uvprojx                # Keil 工程文件
│   └── startup_stm32f103xb.s       # 启动文件
│
└── Drivers/                        # (已忽略，由 CubeMX 生成)
    ├── CMSIS/
    └── STM32F1xx_HAL_Driver/
```

> **说明**：`Drivers/` 目录包含 STM32 HAL 库和 CMSIS 文件，由 STM32CubeMX 自动生成，已通过 `.gitignore` 忽略，不纳入版本控制。

---

## 📡 串口通信协议

### 基本参数

| 参数 | 值 |
|------|-----|
| 波特率 | 115200 |
| 数据位 | 8 位 |
| 停止位 | 1 位 |
| 校验位 | 无 |
| 流控制 | 无 |

### 命令列表

| 命令 | 功能 | 响应 |
|------|------|------|
| `JDQ_ON` | 继电器吸合，蜂鸣器响 | 无 |
| `JDQ_OFF` | 继电器释放，蜂鸣器关闭 | 无 |
| `<数字>` | 设置 PWM 最大亮度值（0~500） | `最大亮度已成功调至<数字>` |

### 通信示例

```
上位机发送: JDQ_ON
STM32 响应: (继电器吸合，OLED 显示 "继电器开启")

上位机发送: JDQ_OFF
STM32 响应: (继电器释放，OLED 显示 "继电器关闭")

上位机发送: 300
STM32 响应: 最大亮度已成功调至300
```

> **注意**：所有命令以 `\r` (回车) 结尾。命令大小写敏感。

---

## 🔧 软件功能说明

### 1. PWM 呼吸灯

- 使用 TIM4 产生 PWM 波，频率约 **2kHz**
- 占空比从 0% 到 100% 周期性变化
- 当前占空比实时显示在 OLED 上（精确到 0.1%）
- 可通过串口发送数字（0~500）修改最大亮度值

### 2. OLED 显示

- 实时显示 PWM 占空比百分比
- 支持中文字符显示（16×16 / 24×24 / 32×32）
- 支持 ASCII 字符显示（8×16 / 12×24）

### 3. 按键功能

- **KEY1** / **KEY2**：按下时触发蜂鸣器响 50ms
- 按键值通过串口打印：`key=1` 或 `key=2`
- 按键消抖处理（30ms 延时）

### 4. 继电器控制

- 通过串口命令 `JDQ_ON` 吸合继电器
- 通过串口命令 `JDQ_OFF` 释放继电器
- 继电器状态变化时蜂鸣器同步响应

---

## 🚀 快速开始

### 前置条件

| 工具 | 说明 |
|------|------|
| **Keil MDK v5** | ARM 开发环境，需安装 STM32F1xx 支持包 |
| **STM32CubeMX** | (可选) 用于重新生成初始化代码 |
| **串口助手** | 如 SecureCRT、Putty、SSCOM 等 |
| **ST-Link / J-Link** | 烧录调试工具 |

### 步骤 1：克隆项目

```bash
git clone https://github.com/你的用户名/STM32_UART_HostComm.git
cd STM32_UART_HostComm
```

### 步骤 2：打开工程

- 使用 Keil MDK v5 打开 `MDK-ARM/UART.uvprojx`
- 确认已安装 **STM32F1xx_DFP** 器件支持包

### 步骤 3：编译 & 烧录

1. 按 `F7` 编译工程
2. 连接 ST-Link 烧录器
3. 按 `F8` 下载程序到 MCU

### 步骤 4：串口连接

1. 使用 USB 转 TTL 模块连接 PA9 (TX) 和 PA10 (RX)
2. 打开串口助手，设置波特率 **115200**
3. 发送命令测试（末尾加回车）

---

## 📊 功能演示

```
┌─────────────────────────────────────────────────────────────┐
│                     OLED 显示界面                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                                                       │  │
│  │            ████████████████░░░░░░  60.0%              │  │
│  │                                                       │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  串口命令示例:                                               │
│  > JDQ_ON    → 继电器吸合，蜂鸣器响                           │
│  > JDQ_OFF   → 继电器释放，蜂鸣器关闭                         │
│  > 300       → 亮度设为 60% (300/500)                        │
│                                                             |
│  按键反馈:                                                   │
│  > 按 KEY1   → 蜂鸣器响 50ms，串口打印 "key=1"                │
│  > 按 KEY2   → 蜂鸣器响 50ms，串口打印 "key=2"                │
└─────────────────────────────────────────────────────────────┘
```

---

