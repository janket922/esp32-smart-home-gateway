# 基于 ESP32-S3 与 STM32 的分布式环境监测及图像采集终端

面向**低成本火灾风险远程监测**场景的功能原型。STM32 环境感知节点采集温度、湿度和光照度，ESP32-S3 视觉采集网关接收环境数据、采集现场图像，并通过 MQTT 上报，供远端人员查看和研判。本仓库包含 ESP32-S3 网关固件及双节点接口规范。

## 低成本火灾风险远程监测

环境传感器布置在靠近潜在风险点的位置，采集该处的温湿度与光照度。OV2640 与 ESP32-S3 布置在相对远离潜在热源、仍能看到监测区域的位置，设计目的是降低相机在图像上传前受热损坏的风险。两个 MCU 通过有线 CAN 连接，使各自的部署位置能按环境采样和取景需要独立选择。

![低成本火灾风险远程监测部署示意。近风险区域布置 STM32 和环境传感器，较远观察位置布置 OV2640 和 ESP32-S3，两端经 CAN 连接，远端人员查看环境数据和现场图像。](docs/diagrams/fire-risk-monitoring-layout.svg)

低成本是方案设计目标。图中的相对位置用于说明空间分离的动机，实际部署距离、耐热能力和成本仍待测量。当前原型支持人工查看。火灾自动识别、多传感器融合判定、异常联动抓拍与自动告警尚未实现。

## 分布式系统架构设计

![分布式系统架构。AHT20 和 BH1750 经 I²C 接入 STM32，环境报文经 CAN ISO-TP 到达 ESP32-S3。OV2640 JPEG 经 DVP 进入网关，图像与环境数据由独立任务封装并通过 Wi-Fi 和 MQTT 发布。](docs/diagrams/distributed-system-architecture.svg)

| 节点 | 职责与接口 |
| --- | --- |
| STM32 环境感知节点 | 经 I²C 读取 AHT20 温湿度与 BH1750 光照度，通过 CAN ISO-TP 发送环境样本。节点源码由独立 STM32 工程维护。 |
| ESP32-S3 视觉采集网关 | 经 TWAI 接收 CAN ISO-TP 环境报文，经 DVP/V4L2 采集 OV2640 JPEG。按键控制连续 JPEG 采集，环境数据和图像分别由独立 FreeRTOS 任务发布。 |
| MQTT 云端与远端查看 | 联调使用百度智能云 IoT。环境数据以 JSON 发布，图像逐帧封装为 Base64 JSON，PC 接收工具订阅并还原 JPEG 图像。 |

图像采集和上传通过 FreeRTOS 空闲、就绪双队列解耦。PSRAM 中的固定帧池包含 6 个缓冲，每个上限 30 KiB，队列传递帧指针。空闲缓冲耗尽时，采集端可复用最旧且尚未被上传任务持有的就绪帧。关闭或复位时，服务层等待持帧任务归还缓冲。接口和所有权规则见 [《分布式环境监测及图像采集架构与数据流规范》](docs/业务架构与数据流规范.md)。

## MQTT 图像传输实物验证

项目已收录 MQTT 接收截图、开发板实物照片和图传演示视频。

![开发板与 PC 接收端实物验证](验证2.jpg)

- [查看接收截图与完整验证资料](docs/validation/README.md)
- [打开图传演示视频](mqtt摄像头验证.mp4)
- [下载第三方 PC 图传验证工具](tools/mqtt-image-validator/README.md)

PC 验证工具来自第三方，原作者及应用许可信息尚待核实。工具包已排除本地登录配置。

## 硬件与开发环境

- 正点原子 DNESP32S3 开发板，ESP32-S3，16 MiB Flash，八线 PSRAM。
- OV2640 DVP 摄像头、XL9555 IO 扩展器、按键和 LED。
- STM32 环境感知节点、AHT20、BH1750 及两端 CAN 收发器。发送端须匹配接口规范中的 CAN ID 和报文布局。
- 构建验证使用 ESP-IDF **v6.0.1**。引脚与摄像头、PSRAM、分区设置保存在 `sdkconfig.defaults`。换板前请按原理图核对。

## 本机凭据

版本库中的 `Components/Svc/Svc_Mqtt/Svc_User_Defined.h` 使用 `XX` 占位。真实配置放在同目录的 **`Svc_User_Defined.local.h`**，该文件已被 `.gitignore` 排除。

首次配置时，从公共头文件复制 `#else` 下的宏定义到本地文件，填写 Wi-Fi、MQTT URI、设备 ID、用户名、密码和发布/订阅主题。请为本地文件使用独立的头文件保护宏，例如 `SVC_USER_DEFINED_LOCAL_H`。编译器会自动优先加载本地文件。

原有开发机已保留本地配置；克隆仓库不会获得真实密码。未填写时仍可编译，但不能连接 Wi-Fi 或云平台。可定义 `SVC_USE_PLACEHOLDERS=1` 强制使用占位配置进行构建验证。

MQTT 是否使用 TLS 由 URI 的 `mqtt://` 或 `mqtts://` 决定；使用 TLS 时已配置证书包验证，请按云平台提供的连接参数配置。

## 构建与烧录

在已激活 ESP-IDF v6.0.1 的终端执行：

```sh
idf.py set-target esp32s3
idf.py build
idf.py -p PORT flash monitor
```

将 `PORT` 替换为实际串口。默认应用镜像名为 `build/distributed_env_monitor_gateway.bin`。配置调整可使用 `idf.py menuconfig`。首次构建会下载依赖，厂商摄像头与视频组件源码已随项目保留。生成的 `managed_components` 和构建目录不提交。

## 代码结构

| 目录 | 职责 |
| --- | --- |
| `main` | 系统启动与业务任务初始化 |
| `Components/App` | 图像采集状态机、环境数据接收与两路云端上传 |
| `Components/Svc` | 帧池与所有权、Base64/JSON、MQTT、ISO-TP |
| `Components/ThirdParty/esp_isotp` | 含异步发送生命周期与并发修订的 ISO-TP 组件 |
| `Components/Bsp` | 摄像头、Wi-Fi、按键、LED、XL9555 与厂商组件 |
| `verification` | 历史构建、软件检查与实物资料记录 |
| `reference` | 历史方案参考，不参与固件构建 |

## 验证范围

2026-10-28 的固件检查覆盖 Base64 容量边界、摄像头映射与复制边界、MQTT 事件空指针、Wi-Fi 回调配置生命周期、环境数据 JSON 长度检查及 NVS 启动恢复。

该轮验证包含完整 ESP32-S3 固件构建、13 个自有 C 文件的独立交叉编译和 43 项主机检查。主机检查使用 RTOS 与驱动替身，硬件验证范围以对应实物资料为准。[查看固件检查记录](verification/2026-10-28-review/检查结果.md)。

`pytest_mqtt_ssl.py` 是项目起始模板的 MQTT SSL 示例测试。仓库的业务验证入口列在本节和实物验证一节。

厂商组件的许可证保留在各自目录中。

图像采集与 CAN 同时运行时的 ISO-TP 修订、诊断字段及上板检查方法见 [ISO-TP 联调记录](verification/2026-10-28-isotp/检查结果.md)。
