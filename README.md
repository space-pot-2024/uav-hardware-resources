# 无人机 / 硬件开源项目清单

> 更新日期：2026-12-15；星标、语言以 GitHub 当时接口返回为准。

## 一、主流行控固件

| 项目 | 语言 | 星标 | 说明 |
| --- | --- | --- | --- |
| [ArduPilot/ardupilot](https://github.com/ArduPilot/ardupilot) | C++ | 16,577 | 覆盖多旋翼、固定翼、车、水下机器人，硬件支持面广。 |
| [PX4/PX4-Autopilot](https://github.com/PX4/PX4-Autopilot) | C++ | 13,232 | Pixhawk 生态，支持 ROS2、SITL 仿真，自动驾驶研究常用。 |

## 二、DIY 开源飞控

| 项目 | 语言 | 星标 | 说明 |
| --- | --- | --- | --- |
| [nickrehm/dRehmFlight](https://github.com/nickrehm/dRehmFlight) | C++ | 1,485 | Teensy/Arduino 实现，含 IMU、姿态稳定和 PID，入门友好。 |
| [rtlopez/esp-fc](https://github.com/rtlopez/esp-fc) | C | 919 | ESP32 飞控，DShot、MPU6050/9250、PID 调参。 |
| [qqqlab/madflight](https://github.com/qqqlab/madflight) | C | 532 | 支持 ESP32、树莓派 Pico、STM32，带 MAVLink。 |
| [dRoninFlight/dRonin](https://github.com/dRoninFlight/dRonin) | C | 1,503 | 开源自动驾驶固件，含自整定功能。 |

## 三、地面站与通信链路

| 项目 | 语言 | 星标 | 说明 |
| --- | --- | --- | --- |
| [mavlink/qgroundcontrol](https://github.com/mavlink/qgroundcontrol) | C++ | 5,173 | 跨平台地面站，兼容 PX4 / ArduPilot。 |
| [ArduPilot/MissionPlanner](https://github.com/ArduPilot/MissionPlanner) | C# | 2,439 | ArduPilot 专用任务地面站。 |
| [DroneBridge/ESP32](https://github.com/DroneBridge/ESP32) | C | 1,165 | ESP32 遥数传链路，支持 MAVLink / MSP。 |
| [DroneBridge/DroneBridge](https://github.com/DroneBridge/DroneBridge) | C | 962 | WiFi 广播方式的双向数字链路系统。 |
| [mavlink/MAVSDK](https://github.com/mavlink/MAVSDK) | C++ | 974 | MAVLink 二次开发 C++ API。 |

## 四、开源硬件 / 飞控 PCB

| 项目 | 工程类型 | 星标 | 说明 |
| --- | --- | --- | --- |
| [Prateek-elec/custom-flight-controller-pcb](https://github.com/Prateek-elec/custom-flight-controller-pcb) | KiCad | 0 | STM32F405、ICM-42688-P IMU、BMP388 气压计、MAX7456 OSD、黑匣子 Flash、双 BEC，含原理图和布局；项目较新，星标少但硬件参考价值高。 |

## 五、仿真与自主飞行进阶

| 项目 | 语言 | 星标 | 说明 |
| --- | --- | --- | --- |
| [monemati/PX4-ROS2-Gazebo-YOLOv8](https://github.com/monemati/PX4-ROS2-Gazebo-YOLOv8) | Python | 412 | PX4 SITL + Gazebo + YOLOv8 目标检测。 |
| [iamaisim/ProjectAirSim](https://github.com/iamaisim/ProjectAirSim) | C++ | 978 | 高保真自动驾驶仿真平台。 |

## 学习路线建议

1. 先看 dRehmFlight、esp-fc，理解传感器读取、姿态解算、PID 和电机输出链路。
2. 对照飞控 PCB 仓库，梳理 IMU、气压计、OSD、电源 BEC 的接口连接。
3. 上层固件参考 ArduPilot、PX4；地面站和通信链路再看 QGroundControl、MAVSDK。
4. 自主飞行方向再进入 ROS2、Gazebo 仿真和视觉目标检测项目。
