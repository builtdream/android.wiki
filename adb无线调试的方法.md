adb无线调试步骤：
1，adb kill-server  关闭adb服务

2，adb start-server  重新开启adb服务

3，adb tcpip 5555    开启TCP监听端口

4，adb connect 192.168.1.X   X为手机或设备的IP地址

5，adb devices  查询adb设备列表

可以看到无线设备已经在列表里，可以开始无线调试了！

