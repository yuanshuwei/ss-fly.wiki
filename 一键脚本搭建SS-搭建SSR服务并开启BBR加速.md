购买VPS
---
> 注: 非本人资源
- 推荐主站: www.vps234.com
- 知乎回答: https://www.zhihu.com/question/265515440
- 我买的厂商: Hostwinds $3.59
- Hostwinds速度评测: https://www.vps234.com/usa-vps-hostwinds-review/
- 购买流程: https://www.vps234.com/hostwinds-purchase-tutorial/


一键搭建shaodowsocks
---
### 1. 拉代码
```
git clone git@github.com:yuanshuwei/ss-fly.git
```
### 2. 执行脚本
```
ss-fly/ss-fly.sh -i flyzy2005.com 1024
```
其中 **flyzy2005.com** 换成你要设置的shadowsocks的密码即可（这个flyzy2005.com就是你ss的密码了，是需要填在客户端的密码那一栏的），密码随便设置，最好只包含字母+数字，一些特殊字符可能会导致冲突。而第二个参数1024是端口号，也可以不加，不加默认是1024~（举个例子，脚本命令可以是ss-fly/ss-fly.sh -i qwerasd，也可以是ss-fly/ss-fly.sh -i qwerasd 8585，后者指定了服务器端口为8585，前者则是默认的端口号1024，两个命令设置的ss密码都是qwerasd）  

出现如下界面说明已完成:  
![](https://github.com/flyzy2005/oss/raw/master/imgs/ss-ssr-one-command/ss-fly-success-new.png)

注：如果需要改密码或者改端口，只需要重新再执行一次搭建ss脚本代码就可以了，或者是修改/etc/shadowsocks.json这个配置文件，之后重启ss服务。

### 3. 相关ss操作
```
修改配置文件：vim /etc/shadowsocks.json
停止ss服务：ssserver -c /etc/shadowsocks.json -d stop
启动ss服务：ssserver -c /etc/shadowsocks.json -d start
重启ss服务：ssserver -c /etc/shadowsocks.json -d restart
```

### 4.卸载ss
```
ss-fly/ss-fly.sh -uninstall
```

一键搭建shadowsocksR
---
**再次提醒**，如果安装了SS，就不需要再安装SSR了，如果要改装SSR，请按照上一部分内容的教程先卸载SS！！！

### 1.下载一键搭建ssr脚本（只需要执行一次，卸载ssr后也不需要重新执行）

```
git clone git@github.com:yuanshuwei/ss-fly.git
```

### 2.运行搭建ssr脚本代码

```
ss-fly/ss-fly.sh -ssr
```

### 3.输入对应的参数

执行完上述的脚本代码后，会进入到输入参数的界面，包括服务器端口，密码，加密方式，协议，混淆。可以直接输入回车选择默认值，也可以输入相应的值选择对应的选项：

![](https://github.com/flyzy2005/oss/raw/master/imgs/ss-ssr-one-command/ss-fly-ssr-options.png)

全部选择结束后，会看到如下界面，就说明搭建ssr成功了：

```
Congratulations, ShadowsocksR server install completed!
Your Server IP        :你的服务器ip
Your Server Port      :你的端口
Your Password         :你的密码
Your Protocol         :你的协议
Your obfs             :你的混淆
Your Encryption Method:your_encryption_method
 
Welcome to visit:https://shadowsocks.be/9.html
Enjoy it!
```

### 4.相关操作ssr命令
```
启动：/etc/init.d/shadowsocks start
停止：/etc/init.d/shadowsocks stop
重启：/etc/init.d/shadowsocks restart
状态：/etc/init.d/shadowsocks status
 
配置文件路径：/etc/shadowsocks.json
日志文件路径：/var/log/shadowsocks.log
代码安装目录：/usr/local/shadowsocks
```
5.卸载ssr服务
```
./shadowsocksR.sh uninstall
```


一键开启BBR加速
---
BBR是Google开源的一套内核加速算法，可以让你搭建的shadowsocks/shadowsocksR速度上一个台阶，本一键搭建ss/ssr脚本支持一键升级最新版本的内核并开启BBR加速。

BBR支持4.9以上的，如果低于这个版本则会自动下载最新内容版本的内核后开启BBR加速并重启，如果高于4.9以上则自动开启BBR加速，执行如下脚本命令即可自动开启BBR加速：

```
ss-fly/ss-fly.sh -bbr
```
![](https://github.com/flyzy2005/oss/raw/master/imgs/ss-ssr-one-command/ss-fly-bbr-success-new.png)
装完后需要重启系统，输入y即可立即重启，或者之后输入reboot命令重启。

判断BBR加速有没有开启成功。输入以下命令：
```
sysctl net.ipv4.tcp_available_congestion_control
```
如果返回值为：
```
net.ipv4.tcp_available_congestion_control = bbr cubic reno
```
后面有bbr，则说明已经开启成功了。