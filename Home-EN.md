Welcome to the **SimpleSensorSync Multi-Sensor Time Synchronization Solution**!

To avoid usage issues, we strongly recommend configuring and using in the following order!

1. [Flash the latest firmware](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/Firmware-Flashing-and-Configuration#1-update-firmware-v4)
2. [Configure parameters as needed](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/Firmware-Flashing-and-Configuration#2-configure-sync-board-parameters)
3. [Start the SDK](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/Firmware-Flashing-and-Configuration#3-minimal-sdk-startup)
4. [Connect sensor hardware](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/Sensor-Wiring-Guide)
5. Verify sensor device synchronization ([LiDAR](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/Sensor-Wiring-Guide#lidar-class), [Camera](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/Sensor-Wiring-Guide#camera-sync-verification-method), [IMU](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/Sensor-Wiring-Guide#imu-time-sync-verification))
6. Repeat steps 4 and 5 until all sensors meet synchronization requirements
7. [Run different versions of the SDK](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/SDK-Operation-and-Synchronization)
8. Record ROS data packets and check if timestamp information meets requirements

## 📁 Core Features

### 🚀 [Firmware Flashing & Configuration](Firmware-Flashing-and-Configuration)
- Firmware flashing (Win/Mac/Linux all platforms)
- JSON parameter configuration guide
- First-time startup verification process

### 🔌 [Sensor Wiring Guide](Sensor-Wiring-Guide)
- [MVS User Guide](MVS-User-Guide)
- Reverse polarity protection circuit
- Multi-sensor connection solutions

### ⚙️ [SDK Operation & Synchronization](SDK-Operation-and-Synchronization)
- [C++ SDK Examples](SDK-Examples)
- Multi-sensor synchronization effect verification
- Various usage demo examples
- [Log Usage Guide](Log-Usage-Guide)

### 🧩 [Hardware System Architecture](Hardware-System-Architecture)
- Processor configuration performance
- Built-in IMU performance
- Power tree design
- Interface definition table

### 🛠️ [System Analysis](System-Analysis)
- High-precision time synchronization mechanism
- PPS+PPS synchronization protocol
- JSON feedback data protocol

### [Python](PythonSDK)
- Script synchronization mechanism
- Visualization interface

---

> [📝 中文页面 (Chinese Page)](Home)
