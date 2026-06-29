## Camera Class
### USB Camera with Trigger
<p align="center">
<img  style="width:50%;"  alt="usb_camera" src="https://github.com/user-attachments/assets/1effbbbf-ea17-424a-a7eb-6dd2bf0dacc1">
</p>

### Industrial Camera

<p align="center">
<img  style="width:50%;"  alt="gige_camera" src="https://github.com/user-attachments/assets/e770601d-cc18-4376-9a90-8937e585f13c">
</p>

<p align="center">
<img  style="width:50%;"  alt="gige_power_camera" src="https://github.com/user-attachments/assets/5e8f841e-ea1d-4b7f-86e9-58f105d61db2">
</p>

### RealSense  
<p align="center">
<img  style="width:50%;"  alt="realsense_camera" src="https://github.com/user-attachments/assets/9b6896ac-c429-4aab-a370-3e48b86b5383">
</p>

Note: Some Sync Boards do not support 1.8V triggering.

### Camera Sync Verification Method

Camera hardware sync verification does not require running the SDK; it only needs the trigger signal and the camera to be properly connected. Therefore, we typically use the camera's bundled software, such as Hikvision's MVS, to verify camera synchronization results.

#### 1. Single Camera Sync Verification

1. Open the camera software, e.g., Hikvision's MVS software

For specific software usage, refer to [this page](https://github.com/InfiniteSenseLab/SimpleSensorSync/wiki/MVS-User-Guide)

Follow the tutorial to ensure:
- Camera name is correctly configured
- Camera trigger mode is correctly configured
- Camera exposure time is correctly configured

Afterward, the camera's acquisition frame rate will be displayed in the software interface. When correctly wired and correctly triggered, the camera's acquisition frame rate will match the frame rate set on our Sync Board.

![](https://private-user-images.githubusercontent.com/22969665/458935314-a1d04470-e84e-4d09-b978-50de6b38a60d.jpg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTc2ODE5MTAsIm5iZiI6MTc1NzY4MTYxMCwicGF0aCI6Ii8yMjk2OTY2NS80NTg5MzUzMTQtYTFkMDQ0NzAtZTg0ZS00ZDA5LWI5NzgtNTBkZTZiMzhhNjBkLmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA5MTIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwOTEyVDEyNTMzMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNmZDQ1Y2Y0YTQ2NjA4NTQ5MjUxMGYxM2Q3NjI5YWJlNjBjOTY0N2RmY2U0Nzc2ODNlM2U3NWMxNTI3Y2Q0NzQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.Gw9XC3w7e5Mz8m1xLb8RMYNPSWKX7KbyAD6SjmrhswE)

The frame rate displayed in the highlighted area of the image should match the set frame rate — this indicates correct camera sync line connection and correct camera triggering.

#### 2. Multi-Camera Synchronization

Method 1:

1. Set the camera frequency to a low frequency, e.g., 1Hz, and place multiple cameras in parallel
2. Use the camera software to open multiple camera streams
3. Wave an object in front of the lenses and observe whether the position of the moving object is consistent across the multiple captured images.

![](https://github.com/user-attachments/assets/07a2b95c-616e-4361-ad59-4c119013a05c)

Method 2:
1. Set the camera frequency to a low frequency, e.g., 1Hz, and place multiple cameras in parallel
2. Use the camera software to open multiple camera streams
3. Display a rapidly changing clock on a phone or other device, and observe whether the times captured by multiple cameras are consistent

## LiDAR Class

### Preface

Our synchronization is based on UTC time, so we need to obtain UTC time from the host computer and then send it to the LiDAR system. Therefore:

1. All LiDAR synchronization requires running the SDK to obtain the correct sync time.
2. UTC time will be converted to Unix timestamps, so the baseline for verifying synchronization is whether the time on [this webpage](https://tool.chinaz.com/tools/unixtime.aspx) and the time published by the LiDAR are essentially consistent. (LiDAR processing may have slight delays)

Any type of LiDAR can use the above method to verify synchronization status.

### Mid360

<p align="center">
<img  style="width:50%;"  alt="mid360" src="https://github.com/user-attachments/assets/232f7f24-ebf2-422d-9319-24accb546288">
</p>

### LiDAR Sync Verification Process

1. Connect the cable between the LiDAR and the Sync Board
2. Run the minimal SDK
3. Open the LiDAR software or host computer to check synchronization status

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/6f19b18b-d045-4f7d-91db-5110022240c7" />

Correct synchronization indicators:
1. GPS Sync is displayed
2. The current time is within 4-5 seconds slower than the time on [the webpage](https://tool.chinaz.com/tools/unixtime.aspx).

### Livox Hub

![2](https://github.com/user-attachments/assets/d135eb64-00ce-4134-a3f3-a8598c836009)

### Livox Converter 1.0

Currently, devices using Livox Converter 1.0 by default include:

- Mid-40
- Mid-100

Wiring Example:

![3](https://github.com/user-attachments/assets/529c69ff-3e6e-4774-a704-fe2fb1a80746)

> Since the PC needs to receive GPRMC data and then send it to the LiDAR via the SDK protocol, certain SDK configurations are required:

**Specific modifications should be made according to the official documentation for configuration changes**

[Official Documentation](https://livox-wiki-cn.readthedocs.io/zh-cn/latest/tutorials/other_product/timestamp_sychronization.html)

## RoboSense LiDAR

**RoboSense LiDAR does not support TTL-level sync data, so the TTL level must be converted to RS-232 level.**

For specific sync wiring, refer to: https://blog.csdn.net/weixin_43247057/article/details/128950033

### RoboSense LiDAR Sync Verification

The following status displayed on the LiDAR web interface indicates synchronization:

<img width="917" height="622" alt="image" src="https://github.com/user-attachments/assets/f5a8b6fa-72a7-4872-8909-4ec9ed6f496c" />

The key point is that the GPS Data field has data.

# GPS Class
Currently, GPS sensors only support the NMEA0183 protocol. The protocol level is 3.3V.
<p align="center">
<img  style="width:50%;"  alt="gps" src="https://github.com/InfiniteSenseLab/SimpleSync/blob/main/assets/picture/link/GPS.jpg">
<img  style="width:50%;"  alt="gps_out" src="https://github.com/user-attachments/assets/41249e64-6f34-4bcf-bac6-77860d21e8ff">
</p>

# IMU Class

Currently, only external trigger signal synchronization of IMU is supported, meaning the Time Sync Board generates a pulse that triggers the IMU to acquire one data point. The Time Sync Board records each pulse trigger moment, and the IMU should acquire one data point and immediately send a frame of data to the host computer.

### IMU External Trigger Wiring

- Sync Board trigger line <---> IMU trigger line
- Sync Board GND    <---> IMU GND

### IMU Time Sync Verification

1. Correct wiring
2. Configure IMU frequency to a low-frequency signal, e.g., 1Hz
3. Use a serial assistant or the IMU's bundled software to read IMU data
4. Observe whether the IMU data feedback frequency is the set 1Hz, and whether the IMU data complies with the corresponding communication protocol

# Other Sensor Connection Configurations

> [📝 中文页面 (Chinese Page)](传感器接线图鉴)
