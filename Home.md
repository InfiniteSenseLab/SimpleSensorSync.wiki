欢迎使用**SimpleSensorSync 多传感器时间同步解决方案**！

为避免使用问题，强烈建议按照以下顺序配置并使用！！

1. [烧写最新固件](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/%E5%9B%BA%E4%BB%B6%E7%83%A7%E5%BD%95%E4%B8%8E%E9%85%8D%E7%BD%AE#1-%E6%9B%B4%E6%96%B0%E5%9B%BA%E4%BB%B6v4)
2. [根据需求配置参数](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/%E5%9B%BA%E4%BB%B6%E7%83%A7%E5%BD%95%E4%B8%8E%E9%85%8D%E7%BD%AE#2-%E9%85%8D%E7%BD%AE%E5%90%8C%E6%AD%A5%E6%9D%BF%E5%8F%82%E6%95%B0)
3. [SDK启动](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/%E5%9B%BA%E4%BB%B6%E7%83%A7%E5%BD%95%E4%B8%8E%E9%85%8D%E7%BD%AE#3-%E6%9C%80%E5%B0%8Fsdk%E5%90%AF%E5%8A%A8)
4. [连接传感器硬件](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/%E4%BC%A0%E6%84%9F%E5%99%A8%E6%8E%A5%E7%BA%BF%E5%9B%BE%E9%89%B4)
5. 验证传感器设备的同步([雷达](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/%E4%BC%A0%E6%84%9F%E5%99%A8%E6%8E%A5%E7%BA%BF%E5%9B%BE%E9%89%B4#%E9%9B%B7%E8%BE%BE%E7%B1%BB), [相机](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/%E4%BC%A0%E6%84%9F%E5%99%A8%E6%8E%A5%E7%BA%BF%E5%9B%BE%E9%89%B4#%E7%9B%B8%E6%9C%BA%E5%90%8C%E6%AD%A5%E9%AA%8C%E8%AF%81%E6%96%B9%E6%B3%95), [IMU](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/%E4%BC%A0%E6%84%9F%E5%99%A8%E6%8E%A5%E7%BA%BF%E5%9B%BE%E9%89%B4#imu%E6%97%B6%E9%97%B4%E5%90%8C%E6%AD%A5%E9%AA%8C%E8%AF%81))
6. 重复4,5步骤直到所有传感器满足同步需求
7. [运行不同版本的SDK](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/SDK%E8%BF%90%E8%A1%8C%E4%B8%8E%E5%90%8C%E6%AD%A5)
8. ROS录制数据包，查看时间戳信息是否满足要求

## 📁 核心功能介绍

### 🚀 [固件烧录与配置](固件烧录与配置)
- 固件烧写（Win/Mac/Linux全平台）
- JSON参数配置指南
- 首次启动验证流程

### 🔌 [传感器接线图鉴](传感器接线图鉴)
- [MVS使用指南](MVS使用指南)
- 防反接电路
- 多传感器连接方案

### ⚙️ [SDK运行与同步](SDK运行与同步)
- [C++ SDK示例](SDK示例)
- 多传感器同步效果验证
- 多种使用Demo示例
- [日志使用指南](日志使用指南)

### 🧩 [硬件系统架构](硬件系统架构)
- 处理器配置性能
- 内置IMU性能
- 电源树设计
- 接口定义表


### 🛠️ [系统解析](系统解析)
- 高精度时间同步机制
- PPS+PPS同步协议
- JSON反馈数据协议

### [Python](PythonSDK)
- 脚本同步机制
- 可视化界面

---

> [📝 English Page (英文页面)](Home-EN)

