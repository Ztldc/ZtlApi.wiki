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
  *  [获取jar版本](#获取jar版本)
* 2 [时间](#时间)
* 3 [显示](#显示)
* 4 [网络](#网络)
* 5 [文件](#文件)
* 6 [媒体](#媒体)
* 7 [其他](#其他)

# 系统 
 ## 获取jar版本 <br>
 函数：public String getJARVersion()<br>
 描述：获取 jar 版本号<br>
 用途：当用户拿到的 jar 版本和厂家公布的 jar 不一致时，建议更新。<br>

# 时间
# 显示
# 网络
# 文件
# 媒体
# 其他