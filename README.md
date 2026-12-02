# 3X-UI面板搭建教程，支持vless reality,vmess,hysteria2等常用节点，支持clash verge等常用客户端使用，3xui搭建节点
视频教程：▶ https://youtu.be/1ZwouF8rxlc

### 搭建步骤：
### 一、VPS购买：https://www.vultr.com/?ref=9827682

### 二、搭建工具下载
FinalShell [下载地址>>](https://kjfx.lanzoui.com/iqm6Uosbzha) ， 备用下载地址（含MAC版）：[点击下载>>](http://www.hostbuf.com/t/988.html)

### 三、搭建代码：

    bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)

### 四、放行端口

    iptables -I INPUT -p tcp --dport 443 -j ACCEPT
    iptables -I INPUT -p tcp --dport 80 -j ACCEPT
    #节点和X-UI面板对应的端口也要放行，如果关闭防火墙了这一步可以忽略。

### 五、关闭防火墙
关闭防火墙：<br>
sudo ufw disable

查看防火墙状态：<br>
sudo ufw status

### 翻墙软件下载
Windows（v2rayN）：[点击下载>>](https://github.com/2dust/v2rayN/releases/latest/download/v2rayN-windows-64.zip)<br>
Android（v2rayNG）：[点击下载>>](https://github.com/2dust/v2rayNG/releases/download/2.2.6/v2rayNG_2.2.6_arm64-v8a.apk)<br>
IOS（shadowrocket）：https://github.com/ttcn/AppleID<br>
订阅转换：[点击查看>>](https://acl4ssr-sub.github.io/)

<hr>

### 3X-UI 添加 Hysteria2 节点
端口转发命令：(重启VPS失效)

    iptables -t nat -A PREROUTING -p udp --dport 48000:50000 -j REDIRECT --to-ports 27712

### 相关教程
域名注册解析教程：https://youtu.be/3rRZY0-CH0E
