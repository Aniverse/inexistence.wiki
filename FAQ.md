#### 我用你脚本碰到了 XXXX 的问题咋办？  
请带上出错时候的详细信息（最好是日志）去开 issue，或者 [QQ 群](https://gist.github.com/Aniverse/cc885b91fb7c5d5139c3ffce7e28b0da)里问（尽量避免私聊管理员）  
另外我不保证能解决你的问题  

#### 还有什么别的盒子安装脚本吗？
[QuickBox Lite](https://github.com/amefs/quickbox-lite)、[QuickBox ARM](https://github.com/amefs/quickbox-arm)、[QuickBox](https://quickbox.io/)、[swizzin](https://swizzin.ltd)、[PGBlitz](https://pgblitz.com)、[Cloudbox](https://cloudbox.works/)、[AtoMiC-ToolKit](https://github.com/htpcBeginner/AtoMiC-ToolKit) 了解一下  

#### 软件的配置文件在哪里？

qBittorrent：`/home/用户名/.config/qBittorrent/qBittorrent.conf`  
qBittorrent 种子目录：`/home/用户名/.local/share/data/qBittorrent/BT_backup`  
Deluge：`/root/.config/deluge`  
Transmission：`/root/.config/transmission-daemon/settings.json`  
rTorrent：`/home/用户名/.rtorrent.rc`  
FlexGet：`/home/用户名/.config/flexget/config.yml`  
AutoDL-Irssi：`/home/用户名/.autodl/autodl.cfg`  

#### 如何卸载某个软件？
之前我基本上没考虑过如何卸载，我不是很在乎这个功能 ……  
现在还在早期阶段的新脚本有设计写在功能，不过进度还比较慢  

根据你在运行脚本时候所选择的安装方式，卸载方法实际上也存在差异  
我下边给出的命令都是根据源码安装对应的卸载命令  
如果你不是从源码安装的话，这里的卸载命令可能不适用  
```
systemctl stop qbittorrent@用户名 ; systemctl disable qbittorrent@用户名
rm -rf /home/用户名/.config/qBittorrent
dpkg -r qbittorrent-nox

systemctl stop transmission
rm -rf /root/.config/transmission-daemon
# 源码安装
dpkg -r transmission-daemon
# deb 或者 apt 安装
apt-get -y purge transmission-daemon && apt-get autoremove -y

su 用户名 -c "rt stop"
cd /home/用户名/source/libtorrent* && make uninstall
cd /home/用户名/source/rtorrent* && make uninstall
cd /home/用户名/source/xmlrpc && make uninstall
cd ; rm -rf /var/www/rutorrent /home/用户名/source /home/用户名/.rtorrent.rc

systemctl stop deluged ; systemctl stop deluge-web
rm -rf /root/.config/deluge
cat /log/inexistence/deluge_filelist.txt | xargs rm -rf

systemctl stop flexget@用户名 ; systemctl disable flexget@用户名
rm -rf /home/用户名/.config/flexget
pip3 uninstall flexget
```

#### libtorrent-rasterbar 版本怎么选？
我个人建议用 1.1.14。1.2 的话目前存在一些问题，且 Deluge 1.3.15 和 qBittorrent 4.1.9 不兼容 1.2  
而 Deluge 2.0.x 几乎还没有 PT 站支持，qBittorrent 4.2.1 的性能表现不如 4.1.9  
同时 qBittorrent 4.1.4 及之后的版本不兼容 libtorrent 1.0.x，如果需要使用最新版 qBittorrent，建议使用 libtorrent 1.1.14  

#### Deluge 成天失联怎么办？
这个应该是 libtorrent 的锅，暂无解决办法。
有时候我通过限制网速来降低系统资源占用率，然后就能打开 WebUI 了（用 `xiansu` 命令）  
此外换 libtorrent 1.0 或许可以解决失联，但是相对的 libtorrent 1.0 的 IO 表现会差不少  

#### mingling 脚本有些地方有问题
这个脚本年久失修了，我已经放弃治疗了  





# 脚本无关的一些 FAQ

#### Deluge 和 qBittorrent 哪个更好用，更能刷？
看你自己喜好，别问我。反正我主要用 Deluge  

#### 为什么别人的同型号盒子用同样的客户端刷起来比我好得多？
首先，同型号的盒子之间刷力确实会存在区别，比如硬盘好坏，网络好坏等等。不是说一个型号性能表现就会一样  
再其次，可能别人比你更会使用盒子。使用盒子并不是无门槛的事情，有很多地方都有提升空间。    
另外，不要指望有人分享给你他们的配置，绝大多数人是不会分享的。很简单的一个道理：现在某个大佬比大多数人牛逼，是因为他有独特的使用技巧，如果他把这等技巧公开分享了，那大家都变强了，但与此同时也就意味着，大家都回到了同一个水平上，很难分出高下。  
现在你刷一个种子能到 30 分享率，那是因为有一些垃圾盒子和本地党在给你送流量，如果这些韭菜都变得和你一样强了，你分享率说不定连 1 都维持不了。Red 为什么难刷？就是因为刷的大多都是强力盒子，没多少本地韭菜和垃圾盒子送温暖，竞争就激烈了  

#### bbr、魔改 bbr、bbrplus、ServerSpeeder、LotServer 哪个好用？
自己试试看就知道了，别问我。反正我个人 bbr 和锐速都有在用，看情况决定用哪个  

#### 你推荐用什么盒子？
这个问题和你的预算、用途、刷什么站、你打算怎么刷、打算刷到什么程度很有关系。
预算：比如说 30 每月和 200 每月，可选择范围会差很多  
程度：你是打算 2 个月把馒头刷到 1PB，还是刷个几十 TB 就吸血了？差别也很大  
刷啥：刷 Redacted 和刷 CHDBits 完全是不一样的刷法，对流量要求也差很远  
怎刷：发种刷、手动加种刷、脚本抓免费种刷、RSS 官组刷等等，不同刷法一个月能刷的流量会差很多  
用途：是否需要图形化界面？是否需要 Plex？是否需要压片？等等  
你先要明确自己的实际需求，得出这几个问题的答案，再找人推荐。  
此外，你可以参考下我总结的这份 [特价 seedbox 统计](https://kdocs.cn/l/sNHCWHL2J)来挑选高性价比的盒子  
需要注意的是很多表格里的型号已经绝版了或者涨价了，你得找人收  
