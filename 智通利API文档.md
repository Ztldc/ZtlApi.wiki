# 版本2.9

## 导入JAR并初始化单件对象
* 1.导入ZtlManager包
```java
import ZtlApi.ZtlManager;
```
* 2.声明并实例化 ZtlManager 对象，注意，在实例化对象时需要传入参数 Context。
```java
ZtlManager.GetInstance().setContext(MainActivity.this);
或
ZtlManager.GetInstance().setContext( getApplicationContext() );
```
* 3.开始调用其他API 比如
```java
ZtlManager.GetInstance().getDeviceVersion();//获取设备版本
```

* 1 [系统](#系统)
  * [获取jar版本](#获取jar版本)
  * [获取设备型号](#获取设备型号)
  * [获取系统版本](#获取系统版本)
  * [获取系统SDK版本](#获取系统SDK版本)
  * [获取设备唯一ID](#获取设备唯一ID)
  * [获取内部存储大小](#获取内部存储大小)
  * [获取剩余运行内存](#获取剩余运行内存)
  * [获取内部SD卡路径](#获取内部SD卡路径)
  * [获取外部SD卡路径](#获取外部SD卡路径)
  * [获取U盘路径](#获取U盘路径)
  * [休眠](#休眠)
  * [唤醒](#唤醒)
  * [关机](#关机)
  * [重启](#重启)
  * [截取当前屏幕](#截取当前屏幕)
  * [设置系统桌面](#设置系统桌面)
  * [判断包名对应的APP是否存在](#判断包名对应的APP是否存在)
  * [恢复出厂设置](#恢复出厂设置)
  * [打开设置界面](#打开设置界面)
  * [打开WiFi界面](#打开WiFi界面)
  * [打开/关闭导航栏与状态栏](#打开/关闭导航栏与状态栏)
  * [获取当前导航栏状态](#获取当前导航栏状态)
  * [设置USB调试状态](#设置USB调试状态)
  * [获取USB调试状态](#获取USB调试状态)
  * [打开/关闭OTG功能](#打开/关闭OTG功能)
  * [判断OTG是否已打开](#判断OTG是否已打开)
  * [设置生成序列号](#设置生成序列号)
  * [获取生成的序列号](#获取生成的序列号)
  * [设置开机自启动](#设置开机自启动)
  * [获取设置的开机自启动APP包名](#获取设置的开机自启动APP包名)
  * [获取设置的开机自启动APP的类名](#获取设置的开机自启动APP类名)
  * [启动另一个APP](#启动另一个APP)
  * [静默安装APK](#静默安装APK)
  * [静默安装APK(无需root权限)](#静默安装APK(无需root权限))
  * [卸载APP](#卸载APP)
  * [静默安装APK并且重启系统](#静默安装APK并且重启系统)
  * [安装APP并启动安装的APP](#安装APP并启动安装的APP)
  * [守护进程，保持置顶状态](#守护进程，保持置顶状态)
  * [取消守护进程](#取消守护进程)
  * [保活某个服务](#保活某个服务)
  * [取消保活某个服务](#取消保活某个服务)

* 2 [时间](#时间)
  * [获取系统日期](#获取系统日期)
  * [获取系统时间](#获取系统时间)
  * [立刻同步网络时间](#立刻同步网络时间)
  * [设定同步时间的间隔](#设定同步时间的间隔)
  * [设置系统日期与时间](#设置系统日期与时间)
  * [判断系统的时区是否为自动获取](#判断系统的时区是否为自动获取)
  * [设置系统时区开关](#设置系统时区开关)
  * [判断系统的时间是否自动获取](#判断系统的时间是否自动获取)
  * [设置系统的自动确定日期与时间开关](#设置系统的自动确定日期与时间开关)
  * [定时关机](#定时关机)
  * [定时开机](#定时开机)
  * [设置系统指定某天定时关机](#设置系统指定某天定时关机)
  * [设置系统指定某天定时开机](#设置系统指定某天定时开机)

* 3 [显示](#显示)
  * [获取屏幕分辨率](#获取屏幕分辨率)
  * [获取屏幕分辨率Y轴像素](#获取屏幕分辨率Y轴像素)
  * [获取屏幕分辨率X轴像素](#获取屏幕分辨率X轴像素)
  * [获取屏幕显示密度](#获取屏幕显示密度)
  * [设置屏幕显示密度](#设置屏幕显示密度)
  * [是否设置背光反向](#是否设置背光反向)
  * [获取背光是否已反向](#获取背光是否已反向)
  * [获取当前亮度](#获取当前亮度)
  * [获取最大亮度值](#获取最大亮度值)
  * [增大亮度值](#增大亮度值)
  * [降低亮度值](#降低亮度值)
  * [设置系统亮度](#设置系统亮度)
  * [设置屏幕方向](#设置屏幕方向)
  * [获取屏幕方向](#获取屏幕方向)
  * [设置触摸方向](#设置触摸方向)
  * [获取触摸方向](#获取触摸方向)
  * [获取支持的分辨率列表](#获取支持的分辨率列表)
  * [设置分辨率](#设置分辨率)

* 4 [网络](#网络)
  * [获取MAC地址](#获取MAC地址)
  * [获取IPv4地址](#获取IPv4地址)
  * [获取当前连接的网络类型](#获取当前连接的网络类型)
  * [指定wifi掉线重连](#指定wifi掉线重连)
  * [指定wifi停止掉线重连](#指定wifi停止掉线重连)
  * [禁用或启用网络ADB](#禁用或启用网络ADB)
  * [打开热点](#打开热点)
  * [关闭热点](#关闭热点)
  * [获取指定网络的IPv4地址](#获取指定网络的IPv4地址)
  * [设置以太网配置信息](#设置以太网配置信息)
  * [设置WIFI配置信息](#设置WIFI配置信息)
  * [启用/禁用4G模块断线自动重连](#启用/禁用4G模块断线自动重连)
  * [获取4G模块IMEI信息](#获取4G模块IMEI信息)
  * [获取SIM卡TEL信息](#获取SIM卡TEL信息)
  * [获取SIM卡ICCID信息](#获取SIM卡ICCID信息)
  * [获取SIM卡IMSI信息](#获取 SIM 卡 IMSI 信息)
  * [获取SIM卡运营商信息](#获取SIM卡运营商信息)

* 5 [文件](#文件)
  * [获取文件后缀名](#获取文件后缀名)
  * [判断文件是否存在](#判断文件是否存在)
  * [计算GPIO值](#计算GPIO值)
  * [设置GPIO输出值](#设置GPIO输出值)
  * [获取GPIO值](#获取GPIO值)
  * [设置GPIO方向](#设置GPIO方向)
  * [获取GPIO方向](#获取GPIO方向)

* 6 [媒体](#媒体)
  * [获取系统最大音量](#获取系统最大音量)
  * [获取系统当前音量](#获取系统当前音量)
  * [增大音量](#增大音量)
  * [降低音量](#降低音量)
  * [设置音量值](#设置音量值)
  * [设置相机方向](#设置相机方向)
  * [获取相机方向](#获取相机方向)
  * [判断相机是否镜像](#判断相机是否镜像)
  * [设置相机是否镜像](#设置相机是否镜像)

* 7 [其他](#其他)
  * [打开性能监控小程序](#打开性能监控小程序)
  * [获取CPU可用频率](#获取CPU可用频率)
  * [设置CPU频率](#设置CPU频率)

# 系统 
 ## 获取jar版本

 函数：public String getJARVersion()<br>
 描述：获取 jar 版本号<br>
 用途：当用户拿到的 jar 版本和厂家公布的 jar 不一致时，建议更新。<br>
 示例：
```java
 String JARVersion = ZtlManager.GetInstance().getJARVersion();//JARVersion为获取到的jar版本号
```

 ## 获取设备型号

 函数：public static String getDeviceVersion()<br>
 描述：获取 Android 设备型号。<br>
 用途：可以通过读取这个 api 适配不同的板子，写不同的功能代码。<br>
 示例：
```java
 String DeviceVersion = ZtlManager.GetInstance().getDeviceVersion();//DeviceVersion 为获取到的设备型号
```

 ## 获取系统版本

 函数：public static String getAndroidVersion()<br>
 描述：获取 Android 设备系统版本号<br>
 用途：可以通过读取这个 api 适配不同的操作系统版本，写不同的功能代码。<br>
 示例：
```java
 String AndroidVersion = ZtlManager.GetInstance().getAndroidVersion();//AndroidVersion 为获取到的设备型号
```

 ## 获取系统SDK版本

 函数：public int getSDKVersion()<br>
 描述：获取 Android 设备系统版本号<br>
 用途：可以通过读取这个 api 适配不同的操作系统，写不同的功能代码。<br>
 示例：
```java
 String getSDKVersion = ZtlManager.GetInstance().getSDKVersion();//getSDKVersion 为获取到的SDK版本号
```

 ## 获取设备唯一ID

 函数：public String getDeviceID()<br>
 描述：获取 Android 设备唯一序列号<br>
 示例：
```java
 String DeviceID = ZtlManager.GetInstance().getDeviceID();//DeviceID 为获取到的设备唯一ID
```

 ## 获取内部存储大小

 函数：public long getTotalInternalMemorySize()<br>
 描述：获取内部存储空间总大小，相当于电脑的硬盘空间大小<br>
 用途：可以写一些监听内存的代码，转换 GB 需要将返回的结果/1024/1024/1024
 示例：
```java
 long MemorySize = ZtlManager.GetInstance().getTotalInternalMemorySize();//MemorySize 为获取到设备内部存储大小(字节)
```

 ## 获取剩余运行内存

 函数：public long getFreeMemorySize()<br>
 描述：获取剩余的运行内存<br>
 用途：可用于监听 app 内存使用情况，用来查看是否有内存泄漏。接口返回的是字节，转换 GB 需要/1024/1024/1024
 示例：
```java
 long FreeMemorySize = ZtlManager.GetInstance().getFreeMemorySize();//FreeMemorySize 为获取到的剩余运行内存(字节)
```

 ## 获取内部SD卡路径

 函数：public String getInternalSDCardPath()<br>
 描述：获取 Android 设备内部 sdcard 路径<br>
 示例：
```java
 String sdcardPath = ZtlManager.GetInstance.getInternalSDCardPath();//sdcardPath 为 Android 设备内部 SDcard 路径
```

 ## 获取外部SD卡路径

 函数：public String getExternalSDCardPath()<br>
 描述：获取 Android 设备外部 sdcard 路径，比如说 TF 卡。<br>
 示例：
```java
 String externalSDCardPath = ZtlManager.GetInstance.getExternalSDCardPath();//externalSDCardPath 为 Android 设备外部 SD 卡路径
```

 ## 获取U盘路径

 函数：public String getUsbStoragePath()<br>
 描述：获取 Android 设备 USB 储存器路径<br>
 备注：因为监听系统广播的 media_mounted 返回的路径各个平台都不统一，所以如果想获取 精确的 U 盘路径，推荐使用此接口。当 U 盘插入一段时间后，才能够返回正确的值。不插入 U 盘则返回 null。<br>
 示例：
```java
 String usbPath = ZtlManager.GetInstance.getUsbStoragePath();//usbPath 为 Android 设备的 U 盘存储器路径
```

 ## 休眠

 函数：public void sleep()<br>
 描述：设置 Android 系统进入休眠状态<br>
 备注：需系统固件支持。 验证方法见文末附注。<br>
 说明：使用该接口不需要权限。在休眠状态下需定时执行唤醒语句，否则需要重启机器才能 唤醒。注意：如果需要休眠后，要使当前 activity 继续运行，则需添加权限，并且需要添 加权限： <uses-permission android:name="android.permission.WAKE_LOCK" /> 然后在 activity 里写： getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);<br>
 示例：
```java
 ZtlManager.GetInstance.sleep();//Android 设备进入休眠状态
```

 ## 唤醒

 函数：public void awake()<br>
 描述：设置 Android 系统从休眠状态进入唤醒状态<br>
 备注：需系统固件支持。 验证方法见文末附注。
 示例：
```java
 ZtlManager.GetInstance.awake();//Android 设备进入休眠状态
```

 ## 关机

 函数：public void shutdown()<br>
 描述：使 Android 系统进入关机状态。<br>
 备注：需系统固件支持。 验证方法见文末附注。
 注意：在 OTG 连接到电脑的情况下，会导致关机变重启
 示例：
```java
 ZtlManager.GetInstance().shutdown();//Android 系统进入关机状态
```

 ## 重启

 函数：public void reboot(int delay)<br>
 描述：重启 Android 系统<br>
 备注：需系统固件支持。 验证方法见文末附注。
 参数说明：delay：传入延迟时间，如不需要延迟，传入0即可
 注意：在 OTG 连接到电脑的情况下，会导致关机变重启
 示例：
```java
 ZtlManager.GetInstance().reboot(10);//10 秒后进入重启
```

 ## 截取当前屏幕

 函数：public void startScreenShot(String path,String fileName)<br>
 描述：截取当前屏幕并保存到指定路径<br>
 参数说明：path：保存截图路径。fileName：文件名，后缀名需要为.png
 示例：
```java
 ZtlManager.GetInstance.startScreenShot("/sdcard/","1.png");// 截取当前屏幕保存到/sdcard/1.png
```

 ## 设置系统桌面

 函数：public void setLauncher(String pkgage,String Activity)<br>
 描述：设置 Android 系统桌面，需要设置的 APP 必须已存在，否则设置不成功，且不报错。如果需要恢复成默认桌面，参数传入 null 即可。<br>
 备注：需系统固件支持。 验证方法见文末附注。
 参数说明：path：保存截图路径。fileName：文件名，后缀名需要为.png
 示例：
```java
 /** 注意：设置的程序需要有以下属性成为桌面程序：
  * <category android:name="android.intent.category.HOME"/> 
  * <category android:name="android.intent.category.DEFAULT"/> 
 */
 ZtlManager.GetInstance.setLauncher("com.ztl.test","com.ztl.test.MainActivity");// 替换 Android 系统桌面为 test 的 MainActivity
```

# 时间
# 显示
# 网络
# 文件
# 媒体
# 其他
