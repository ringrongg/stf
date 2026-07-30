---
title: '安装fedora workstation 44 时需要做的事情'
description: ''
pubDate: 'Jul 30 2025'
heroImage: ''
tags: ['fedora','firefox']
---
### 首先是在安装界面允许启用第三方软件仓库
如果没有意外的话，你会在这里卡住，显示未响应，点击等待即可，一般等5分钟就会到输入用户名密码的界面。
### 替换软件源
我这里选择替换清华源，还有阿里和中科大镜像源可选择
~~~
sudo sed -e 's|^metalink=|#metalink=|g' \
    -e 's|^#baseurl=http://download.example/pub/fedora/linux|baseurl=https://mirrors.tuna.tsinghua.edu.cn/fedora|g' \
    -i.bak \
    /etc/yum.repos.d/fedora.repo \
    /etc/yum.repos.d/fedora-updates.repo
sudo dnf makecache
~~~
要使用flatpak，可以单独修改
~~~
sudo flatpak remote-modify flathub --url=https://mirrors.ustc.edu.cn/flathub
~~~
要安装闭源驱动或者steam，启用RPM Fusion等第三方仓库
~~~
sudo dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
~~~
### 使用dnf搜索，查看，安装软件
模糊搜索，匹配包名和描述，只匹配包名加 --name
```
dnf search nginx 
```
查看所有，
```
dnf list 
```
查看全部已安装，可以在加上包名，过滤
```
dnf list installed
```
管道过滤
```
dnf list installed | grep nginx
```
带有devel的包名 = development 开发配套包，包含头文件，静态库、库符号连接、pkgconfig文件，开发文档，示例源码，debian用dev ，
noarch表示 No Architecture 无架构依赖，任何架构服务器都能安装
### 如果你想用firefox看视频直播
打开firefox的about:support页面，找到Media部分，我这里显示H264硬件解码不支持
#### 解决硬解
intel核显 需要intel-media-driver
AMD显卡 需要mesa-va-drivers
intel VA_API 驱动：libva-utils
使用dnf search intel-media-driver
匹配到intel-media-driver.x86_64，安装即可
#### fedora的ffmpeg-free包禁用了H264
```
sudo dnf install ffmpeg --allowerasing
```
重启firefox就可以了