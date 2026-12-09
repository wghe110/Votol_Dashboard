# esp32-s3获取蓝德7280s信息并显示

## 硬件
- esp32-s3
- 屏幕：1.28TFT ver1.0 IC驱动：[GC9A01](https://github.com/Bodmer/TFT_eSPI) 
- 开发工具：arduino IDE

## 接线

| 屏幕引脚丝印 | ESP32-S3 引脚 | 功能说明 |
| :--- | :--- | :--- |
| **VCC** | `3V3` | 电源正极 (3.3V) |
| **GND** | `GND` | 电源负极（共地） |
| **SCL** | `GPIO 12` | SPI 时钟信号线 (SCLK) |
| **SDA** | `GPIO 11` | SPI 数据发送线 (MOSI) |
| **DC** | `GPIO 10` | 数据/命令切换引脚 |
| **CS** | `GPIO 13` | 屏幕片选信号 |
| **RST** | `GPIO 9` | 屏幕硬件复位信号 |
| **BLK** | `3V3` (或 `GPIO 14`) | 背光控制（接 3V3 为常亮，接 GPIO 14 可调光） |

## 目录说明
```text
votol-dashboard/                      # 1. 项目根目录（必须与主 .ino 文件同名）
├── Votol_Dashboard.ino               # 2. 程序总入口（只放 setup 和 loop 调度逻辑）
├── README.md                         # 3. 项目说明文档（记录接线引脚表、协议版本、功能说明）
├── .gitignore                        # 4. Git 版本控制忽略文件（忽略编译生成的临时文件）
│
├── config/                           # 5. 全局配置目录
│   └── PinConfig.h                   #    集中管理所有硬件引脚号、波特率、屏幕分辨率等常量
│
├── src/                              # 6. 核心源码目录（Arduino 官方唯一认可自动递归编译的文件夹）
│   ├── drivers/                      #    【硬件驱动层】直接与物理外设打交道
│   │   ├── Votol_UART.h              #    蓝德控制器底层串口收发与字节校验
│   │   └── Votol_UART.cpp
│   │
│   ├── ui/                           #    【界面显示层】负责屏幕图形绘制与刷新
│   │   ├── Dashboard_UI.h            #    仪表盘主界面（速度表、电压弧线、状态图标）
│   │   ├── Dashboard_UI.cpp
│   │   └── Fonts_Assets.h            #    自定义图标位图数组或特殊字体数据
│   │
│   └── app/                          #    【业务逻辑层】处理数据换算与状态机
│       ├── Data_Processor.h          #    将原始转速换算为 km/h、计算剩余电量百分比
│       └── Data_Processor.cpp
│
└── data/                             # 7. 静态资源目录（用于上传到 ESP32 的 SPIFFS/LittleFS 文件系统）
    └── boot_logo.bin                 #    存放开机 Logo 图片或配置文件（不占用程序代码区）
```
## 点亮屏幕demo代码
```c++
#include <TFT_eSPI.h>

TFT_eSPI tft = TFT_eSPI();

void setup() {
  tft.init();                // 初始化 GC9A01 屏幕
  tft.setRotation(0);        // 屏幕方向 (0, 1, 2, 3 可根据安装角度调整)
  tft.fillScreen(TFT_BLACK); // 清屏为纯黑

  // 画一个圆形表盘外框
  tft.drawCircle(120, 120, 115, TFT_CYAN);
  tft.drawCircle(120, 120, 112, TFT_BLUE);

  // 居中显示文字
  tft.setTextDatum(MC_DATUM); // 设置文字对齐基准为正中心
  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  tft.drawString("VOTOL", 120, 75, 4); // 标题

  tft.setTextColor(TFT_GREEN, TFT_BLACK);
  tft.drawString("00", 120, 125, 7);   // 模拟大号数字速度显示

  tft.setTextColor(TFT_LIGHTGREY, TFT_BLACK);
  tft.drawString("km/h", 120, 175, 2); // 单位
}

void loop() {
  // 屏幕点亮后无需循环刷新静态内容
}
```