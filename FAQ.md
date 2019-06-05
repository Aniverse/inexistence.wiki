#### 我用你脚本碰到了 XXXX 的问题咋办？  
请带上出错时候的详细信息（最好是日志）去开 issue，或者 QQ、TG 私聊我（不要群里 @ 我，不容易看到）  
至于我 QQ、TG 号是什么你自己看着办了，尽量 QQ 或者 issue，TG 我不是经常上  
另外我不保证能解决你的问题  

#### 你的脚本怎么这么垃圾？
[QuickBox](https://quickbox.io/)、[swizzin](https://swizzin.ltd)、[PGBlitz](https://pgblitz.com)、[Cloudbox](https://cloudbox.works/)、[AtoMiC-ToolKit](https://github.com/htpcBeginner/AtoMiC-ToolKit) 了解一下  

#### 如何卸载某个软件？
我基本上没考虑过如何卸载，作为一名成天重装系统全盘格式化的人来说我不是很在乎这个 ……  
卸载这个功能以后再说，如果你一定要卸载的话往下看  

其实根据你在运行脚本时候所选择的安装方式，卸载方法实际上也存在差异  
我这里给出的命令都是根据源码安装对应的卸载命令，不过也不是卸载得很干净  
如果你不是从源码安装的话，这里的卸载命令可能不适用  
```
systemctl stop qbittorrent@用户名
rm -rf /home/用户名/.config/qBittorrent
dpkg -r qbittorrent-nox

systemctl stop transmission
rm -rf /root/.config/transmission-daemon
dpkg -r transmission-daemon

su 用户名 -c "rt stop"
cd /home/用户名/source/libtorrent* && make uninstall
cd /home/用户名/source/rtorrent* && make uninstall
cd /home/用户名/source/xmlrpc && make uninstall
cd ; rm -rf /var/www/rutorrent /home/用户名/source /home/用户名/.rtorrent.rc

systemctl stop deluged ; systemctl stop deluge-web
rm -rf /root/.config/deluge
cat /log/inexistence/deluge_filelist.txt | xargs rm -rf
```

#### 软件的配置文件在哪里？

Deluge：`/root/.config/deluge`  
Transmission：`/root/.config/transmission-daemon/settings.json`  
Flexget：`/root/.config/flexget/config.yml`  
qBittorrent：`/home/用户名/.config/qBittorrent/qBittorrent.conf`  
rTorrent：`/home/用户名/.rtorrent.rc`  

#### libtorrent-rasterbar 版本怎么选？
我个人建议用 1.1.13，1.2 目前 Deluge 和 qBittorrent 的稳定版都还没有适配  
同时 qBittorrent 4.1.4 及之后的版本不兼容 libtorrent 1.1.2 及以前的版本，如果需要使用最新版 qBittorrent，请使用 libtorrent 1.1.13  

#### qBittorrent 哪个版本更能刷？
玄学问题，我不管，你爱用 3.3.11 那就 3.3.11，爱用 4.1.6 就 4.1.6，反正我用最新版  

#### Deluge 成天失联怎么办？
我也不知道，换 libtorrent 1.0 或许可以解决失联，但是相对的 libtorrent 1.0 的 IO 表现会差不少  

#### mingling 脚本有些地方有问题
这个脚本年久失修了，我已经放弃治疗了  




# 脚本无关的一些 FAQ

#### Deluge 和 qBittorrent 哪个更好用，更能刷？
看你自己喜好，别问我。反正我主要用 Deluge  

#### 为什么别人的同型号盒子用同样的客户端刷起来比我好得多？
别问我，问百度和谷歌  

#### bbr、魔改 bbr、bbrplus、ServerSpeeder、LotServer 哪个好用？
自己试试看就知道了，别问我。反正我个人 bbr 和锐速都有在用，看情况决定用哪个  

#### 你推荐用什么盒子？
这个问题和你的预算、刷什么站、打算刷到什么程度很有关系。你先要明确这三个问题的答案。  
这个说来话长，以后再写，无限期咕咕  
