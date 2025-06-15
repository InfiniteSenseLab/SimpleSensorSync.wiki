# 下载安装
```bash
sudo apt-get install libzmq3-dev # 安装ZeroMQ(可选)
git clone git@github.com:InfiniteSenseLab/SimpleSync.git -b main
cd SimpleSync
mkdir build && cd build
cmake ..
make -j
```
# 编译运行
## 运行监听程序(可选)
运行话题监听程序,可以帮助检查是否有数据接收与数据上传频率是否正常，另外monitor也可显示SDK内部Topic的名称。
```bash
cd build/tools
./monitor
```
<p align="center">
<img  style="width:30%;"  alt="monitor" src="https://github.com/InfiniteSenseLab/SimpleSync/blob/main/assets/picture/monitor.png">
</p>
其中，cam_1_trigger (num: 20) 表示图像触发信号，cam_1 (num: 20) 表示图像帧数据。num表示一秒内接收的图像帧数，即频率为20Hz。

## 运行example中的程序
### 运行工业相机Demo
```bash
cd build/examples/GigeCam
./gige_cam
```
## 运行工业相机ROS2节点
### 查看IMU数据
```bash
  sudo apt-get install ros-${ROS_DISTRO}-imu-tools
```
### 内部IMU自带航姿计算
时间同步板搭载了最新推出的ICM42688P，为了方便非紧耦合算法的使用，提供基于6轴IMU的航姿解算功能。

<p align="center">
  <img src="https://github.com/user-attachments/assets/d21e6a10-c017-4c85-8760-4a26a0f28523" width="400">
  <br>
  <img src="https://github.com/user-attachments/assets/893f6ed2-8aad-4f7a-9189-0ad611697ca2" width="400">
</p>


# ROS2
# 编译与运行

##  使用SDKC++开发的基本流程如下：
```C++
// 加入SDK头文件
#include "infinite_sense.h"
// 加入工业相机头文件
#include "mv_cam.h"
using namespace infinite_sense;
// 自定义回调函数
void ImuCallback(const void* msg, size_t) {
  const auto* imu_data = static_cast<const ImuData*>(msg);
  // 处理IMU数据
}
// 自定义回调函数
void ImageCallback(const void* msg, size_t) {
  const auto* cam_data = static_cast<const CamData*>(msg);
  // 处理图像数据
}
int main() {
  // 1.创建同步器
  Synchronizer synchronizer;
  synchronizer.SetUsbLink("/dev/ttyACM0", 921600);

  // 2.配置同步接口
  auto mv_cam = std::make_shared<MvCam>();
  mv_cam->SetParams({{"camera_1", CAM_1}});
  synchronizer.UseSensor(mv_cam);

  // 3.开启同步
  synchronizer.Start();

  // 4.接收数据
  Messenger::GetInstance().SubStruct("imu_1", ImuCallback);
  Messenger::GetInstance().SubStruct("camera_1", ImageCallback);
  // 阻塞线程
  while (true) {
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
  }
  // 5.停止同步
  synchronizer.Stop();
  return 0;
}
```