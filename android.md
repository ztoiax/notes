---
id: android
aliases: []
tags: []
---

<!-- mtoc-start -->

* [Android](#android)
* [原理](#原理)
  * [apk](#apk)
* [第三方优秀资源](#第三方优秀资源)
  * [电脑软件](#电脑软件)
    * [下载商店](#下载商店)
      * [在线下载商店](#在线下载商店)
    * [cli](#cli)
    * [gui](#gui)
  * [原生linux系统运行在手机上](#原生linux系统运行在手机上)
  * [app](#app)
    * [其他](#其他)
    * [工具](#工具)
      * [密码管理器](#密码管理器)
      * [2fa验证](#2fa验证)
    * [系统相关](#系统相关)
      * [adb相关](#adb相关)
      * [性能监控和设备信息查看](#性能监控和设备信息查看)
    * [手势相关](#手势相关)
    * [自动化](#自动化)
    * [应用商店](#应用商店)
    * [手机与电脑和其他设备交互](#手机与电脑和其他设备交互)
      * [投屏和管理手机](#投屏和管理手机)
      * [类似锤子的tnt交互](#类似锤子的tnt交互)
      * [手机变成电脑的监控面板](#手机变成电脑的监控面板)
      * [手机变成电脑外设](#手机变成电脑外设)
      * [手机分享文件或应用给另一部手机](#手机分享文件或应用给另一部手机)
    * [下载器](#下载器)
      * [bt相关](#bt相关)
      * [支持下载各种平台的下载器](#支持下载各种平台的下载器)
    * [浏览器](#浏览器)
    * [邮箱](#邮箱)
    * [编辑器](#编辑器)
      * [markdown编辑器](#markdown编辑器)
    * [多媒体相关](#多媒体相关)
      * [阅读器](#阅读器)
      * [rss订阅](#rss订阅)
      * [图片相关](#图片相关)
      * [视频播放器](#视频播放器)
        * [基于mpv的修改版](#基于mpv的修改版)
        * [剪辑](#剪辑)
      * [音乐播放器](#音乐播放器)
        * [基于平台源的音乐播放器](#基于平台源的音乐播放器)
        * [音乐下载](#音乐下载)
      * [动漫追番](#动漫追番)
      * [漫画](#漫画)
      * [视频压缩](#视频压缩)
    * [应用管理](#应用管理)
      * [android四大组件](#android四大组件)
    * [文件相关](#文件相关)
      * [文件管理器](#文件管理器)
      * [云盘webdav相关](#云盘webdav相关)
      * [文件加密](#文件加密)
      * [文件互传、远程控制](#文件互传远程控制)
      * [数据清理](#数据清理)
      * [数据、文件、图片备份等](#数据文件图片备份等)
      * [文件格式转换](#文件格式转换)
    * [游戏相关](#游戏相关)
    * [网络相关](#网络相关)
      * [DNS相关](#dns相关)
      * [代理工具](#代理工具)
        * [clash](#clash)
    * [查看和修改硬件参数](#查看和修改硬件参数)
    * [安全渗透工具](#安全渗透工具)
    * [虚拟机](#虚拟机)
    * [手机运行linux系统](#手机运行linux系统)
    * [隐藏检查](#隐藏检查)
    * [游戏相关](#游戏相关-1)
    * [浏览器](#浏览器-1)
    * [聊天软件](#聊天软件)
    * [健身相关](#健身相关)
    * [第三方客户端](#第三方客户端)
    * [美化](#美化)
    * [ai](#ai)
      * [agent](#agent)
        * [openclaw](#openclaw)
      * [编排工具](#编排工具)
* [刷机](#刷机)
  * [解bl锁和root相关](#解bl锁和root相关)
  * [刷入recovery、magisk、lsposed](#刷入recoverymagisklsposed)
  * [救砖](#救砖)
    * [magisk模块变砖](#magisk模块变砖)
  * [rom](#rom)
  * [GSI](#gsi)
  * [小刘不是程序员：如何挂载安卓系统镜像？](#小刘不是程序员如何挂载安卓系统镜像)
* [逆向](#逆向)
  * [ida-droid: run ida pro using proot on android](#ida-droid-run-ida-pro-using-proot-on-android)
  * [frida：hook逆向](#fridahook逆向)
* [类似项目](#类似项目)

<!-- mtoc-end -->

# Android

- [Android学习路线](https://roadmap.sh/android)

- [Awesome-Android-Performance](https://github.com/JsonChao/Awesome-Android-Performance)

# 原理

- [（视频）FlashCorpa：系统进阶支线 Vol.7如何防止设备格机](https://www.bilibili.com/video/BV1zM4m1Z7Wj)

- [（视频）小刘不是程序员：Android系统是如何启动的？](https://www.bilibili.com/video/BV1rg4y1M7mh)

## apk

- [（视频）Janwrice：关于Apks的一切|MT管理器|NP管理器|SAI](https://www.bilibili.com/video/BV1Xe4y1M7v9)

# 第三方优秀资源

## 电脑软件

### 下载商店

- [IzzyOnDroid F-Droid Repository](https://apt.izzysoft.de/fdroid/)

- [Github-Store: 平台的 GitHub 应用商店。这是一款基于 Kotlin 开发的跨平台开源应用商店客户端，支持一键发现热门开源项目、下载安装包（如 APK、EXE、DMG 、 AppImage、DEB、RPM等），以及追踪已安装应用并提示更新。](https://github.com/rainxchzed/Github-Store)

- [Komi Store — Open-Source App Store for GitHub Releases](https://komistore.app/)

- [Obtainium: 更新app的商店，可以导入多个源](https://github.com/ImranR98/Obtainium)

- obtainxt：Obtainium的分支，功能更丰富

#### 在线下载商店

- [IzzyOnDroid F-Droid Repository](https://apt.izzysoft.de/fdroid/)
- [Open Source Apps APK for Android - OpenAPK](https://www.openapk.net/)
- [APKCube - Download APK for Android Apps & Games](https://apkcube.com/)

### cli

- [adb-sync](https://github.com/google/adb-sync)

    ```sh
    # 手机同步到电脑         adb-sync --reverse /sdcard/Download/ ~/Downloads
    # 电脑同步到手机         adb-sync -d ~/Downloads /sdcard/Download/
    ```

- [sndcpy：声音投屏（将手机音频转发到电脑）](https://github.com/rom1v/sndcpy)

- [android_aircrack：wifi破解](https://github.com/kriswebdev/android_aircrack)

- [Apktool: apk逆向工具](https://github.com/iBotPeaches/Apktool)

- [android-cli](https://developer.android.com/tools/agents/android-cli)
    - [android/skills](https://github.com/android/skills/tree/main)

### gui

- [kite：小米性能监控工具](https://kite.mi.com/#/documents/instructions/quickstart?id=%e5%bf%ab%e9%80%9f%e5%bc%80%e5%a7%8b)

- [ApkToolPlus: gui版 apk 逆向分析工具](https://github.com/CYRUS-STUDIO/ApkToolPlus?tab=readme-ov-file)

- [blutter: 逆向](https://github.com/worawit/blutter)

- [搞机工具箱](https://jamcz.com/)
    - [搞机工具箱网页版](https://czjam.github.io/gjgjxweb/)

## 原生linux系统运行在手机上

- [postmarketOS // real Linux distribution for phones](https://postmarketos.org/)

## app

### 其他

- [GmsCore：谷歌服务框架的开源替代品。该项目是一个开源的替代 Google Play 服务的解决方案，它可以让无法安装或不想用 Google 服务的用户，运行依赖谷歌服务的 Android 应用。](https://github.com/microg/GmsCore)
- [mgit：git客户端](https://github.com/maks/MGit)

- [DroidGit: git服务器](https://github.com/Olsc/DroidGit)

- [fcitx5：开源输入法](https://github.com/fcitx5-android/fcitx5-android)

- [trime: 同文安卓輸入法平臺3.x/Android-rime/Rime Input Method Engine for Android](https://github.com/osfans/trime)

- [Xime: 我的自用安卓输入法，基于Rime 构建，部分功能由本人设计的本地AI模型驱动，支持五笔/拼音/自定义方案。](https://github.com/ximeiorg/Xime)

- [SmsForwarder（短信转发器）：备用机监控，如应用，短信通知等](https://github.com/pppscn/SmsForwarder)

- [feeel：锻炼动作教学](https://github.com/EnjoyingFOSS/feeel)

- [RTranslator：实时翻译](https://github.com/niedev/RTranslator)

- [shell360：ssh客户端](https://github.com/shell360)

- [Ente Auth：一个开源的双因素认证码管理器](https://github.com/ente-io/ente)


- [GoGoGo：地图定位修改](https://github.com/ZCShou/GoGoGo)

- [Apk.1-Installer：apk.1安装，针对微信传apk文件](https://github.com/Ium-Lab/Apk.1-Installer)

- [Amarok-Hider：隐藏私人文件和应用](https://github.com/deltazefiro/Amarok-Hider)

- [ChangeDetection: 网站变更监控神器](https://github.com/bernaferrari/ChangeDetection)

- [yike-app: 一个简约而不简单的记账 App](https://github.com/xiaojinzi123/yike-app)

- [Voice-Recorder:极简的 Android 语音录音应用。这是一款极简易用的 Android 语音录音应用，支持离线录音、无广告、界面清爽，适用于会议记录、课堂笔记、采访、日常备忘等场景。](https://github.com/FossifyOrg/Voice-Recorder)

- [Alibi: 后台录音和拍视频](https://github.com/Myzel394/Alibi)

- [TorrentSearch: 磁力搜索](https://github.com/prajwalch/TorrentSearch)

- [ShizuCallRecorder: 电话录音](https://github.com/kitsumed/ShizuCallRecorder)

### 工具

- [Multi-Calculator-Android: 多功能计数器。包括汇率计算、存款利息、刻度尺、指南针、亲戚称呼等](https://github.com/YangDai2003/Multi-Calculator-Android)

- [Level: 水平仪和刻度尺](https://github.com/woheller69/Level)
- [Ventoid: 手机通过转接器连接u盘后，可以将系统的iso镜像写入u盘的软件](https://github.com/GPLaider/Ventoid)
- [tiefprompt: 悬浮在别的app窗口上的提词器，可以悬浮多个](https://github.com/Tiefseetauchner/tiefprompt)

#### 密码管理器

- [bitwarden：密码管理器](https://bitwarden.com/download/)

- [protonpass/android-pass: Android code for the Proton Pass application](https://github.com/protonpass/android-pass)

- [keepass2android: 跨平台密码管理器](https://github.com/PhilippC/keepass2android)
#### 2fa验证

- [ente：提供端到端加密的服务，内含基于此服务（Ente）的两款产品，它们分别是云相册（免费试用）和 2FA 验证器（永久免费）。永久免费的 Ente Auth，它可帮助你在移动设备上生成并存储两步验证 (2FA) 令牌。](https://github.com/ente-io/ente)

- [protonpass/android-authenticator](https://github.com/protonpass/android-authenticator)
### 系统相关

- [AidLearning-FrameWork](https://github.com/aidlearning/AidLearning-FrameWork)

- [KernelFlasher：刷、备份、恢复内核](https://github.com/capntrips/KernelFlasher)

- [skyadb: Android 上的 adb 客户端软件，可以很方便的管理安卓手机、平板、电视和盒子。](https://github.com/sky22333/skyadb)

- [AndroidBitmapMonitor：图片内存分析工具](https://github.com/shixinzhang/AndroidBitmapMonitor)

- [Shizuku：为其他app解锁高级权限](https://github.com/RikkaApps/Shizuku)
- [shizuku-next: Shizuku Next - 增强版 Shizuku：悬浮窗配对 + Shell终端 + 模块系统](https://github.com/yijiacloud/shizuku-next)
- [shevery: Shevery - Modernized Android manager with Jetpack Compose, Material 3, and compatibility enhancements.](https://github.com/HmnDev-Tech/shevery)
- [Nightzuku: Shizuku fork with Material 3 Expressive and Android SDK 37 updates](https://github.com/kerneldroid/Nightzuku)

- [Haven: Free SSH, VNC, RDP & SFTP client for Android](https://github.com/GlassHaven/Haven)

- [termux](https://github.com/termux/termux-app)

    - [Termux 高级终端安装使用配置教程](https://www.sqlsec.com/2018/05/termux.html)

- [busybox](https://github.com/meefik/busybox)

- [ZeroTermux](https://github.com/hanxinhao000/ZeroTermux)

    - ZeroTermux 基于 Termux，整合了非常多的脚本和工具，在国内网络环境中部署更简单。
    - 功能：
        - 开启 Web 文件管理，通过网页访问 Termux 以及手机存储部分文件（基于FlieBrowser)
        - 自带文件管理器管理 Termux 文件
        - 一键配置 Termux （换源、美化、安装插件）
        - 一键配置 qemu 虚拟机（甚至可以一键安装 windows7 等）
        - 可通过脚本一键安装 Linux 发行版（Ubuntu、Kail 等等）
            - 通过 proot 容器部署 Linux 发行版（性能损耗较少）

                ```sh
                # 安装 proot-distro 
                pkg install proot-distro 
                # 列出支持的 Linux 发行版
                proot-distro list

                # 安装 Ubuntu
                proot-distro install ubuntu
                # 登录 ubuntu
                proot-distro login ubuntu
                ```

            - 可以通过 Moe 全能脚本、termux-linux-toolx（旧版用的是yutools）这两个脚本工具快速部署Linux 发行版（而且更适合国内网络环境）

        - 开启 SSH
            ```sh
            # 安装 SSH
            pkg install openssh-server
            # 安装 termux-services 退出 termux 重新启动
            pkg install termux-services -y
            # sshd服务设为自启动
            sv-enable sshd 
            # 取消sshd自启动
            sv-disable sshd 
            # 停止sshd服务
            sv down sshd 
            # 启动sshd服务
            sv up sshd 
            # 查看sshd服务运行状态
            sv status sshd
            ```

- [将 Python 程序变成 Android APK](https://github.com/kivy/python-for-android)

- [EtchDroid：无需root，将img写入插入otg线的u盘](https://github.com/EtchDroid/EtchDroid)

- [AnLinux-App：安装linux](https://github.com/EXALAB/AnLinux-App)
    - [在下莫老师：坏了，这回给手机装Linux更简单了，利用Anlinux来手机变电脑](https://www.bilibili.com/video/BV1sK2nYpEEg)

- [KernelFlasher：刷内核](https://github.com/capntrips/KernelFlasher)

- [DualBootPatcher：多重引导。手机多系统启动](https://github.com/chenxiaolong/DualBootPatcher)

- [tiny_computer: 给所有安卓 9 以上 arm64 设备的“PC 应用引擎”平替。你可以在小小电脑上安装 PC 级 WPS、CAJ Viewer、亿图图示等软件。](https://github.com/Cateners/tiny_computer)
- [LogcatReader:查看日志](https://github.com/darshanparajuli/LogcatReader)

- [InstallerX-Revived: 安装器](https://github.com/wxxsfxyzm/InstallerX-Revived)

#### adb相关

- [甲壳虫ADB助手](https://github.com/didjdk/adbhelper)

- [shevery: 可以执行adb命令，还有adb模块插件等](https://github.com/HmnDev-Tech/shevery)

- [Wireless ADB: 开启adb远程端口](https://play.google.com/store/apps/details?id=com.origiq.wirelessadb&hl=en)

- [ADB WiFi：开启adb远程端口。还有adb命令手册](https://www.dagui-smart.com/app/s/3)

- [AxManager: 通过无线adb连接，更方便的执行shell命令](https://github.com/fahrez182/AxManager)

#### 性能监控和设备信息查看

- 逸风工具箱（原澎湃工具箱）

- [FrameX-Android: Android FPS meter and performance overlay powered by Shizuku.](https://github.com/MaheshSharan/FrameX-Android)
- [fpsviewer: A Real-time Fps Tool for Android](https://github.com/SilenceDut/fpsviewer)

- [RvKernel-Manager: Android Kernel Manager with Material 3 Expressive Design](https://github.com/Rve27/RvKernel-Manager)

### 手势相关

- [DroidLab: Gesture Toolkit - Apps on Google Play](https://play.google.com/store/apps/details?id=com.lightsourcelabs.droidlab&hl=en)

- [KeyMapper：可以自定义 Android 设备的按键、指纹和手势操作。无需 ROOT 权限，支持蓝牙和有线键盘，提供灵活的按键重映射体验。](https://github.com/keymapperorg/KeyMapper)

### 自动化

- [Android-Touch-Helper：跳过广告](https://github.com/zfdang/Android-Touch-Helper)

- [李跳跳：跳过广告](https://litiaotiao.cn/)

- [自定义屏幕点击](https://github.com/gkd-kit/gkd)
    - [GKD第三方订阅](https://github.com/Adpro-Team/GKD_THS_List)

- [maestro：移动端 UI 自动化测试框架。这是一款开源的移动端和 Web 应用 UI 自动化测试工具，它采用简单易懂的 YAML 语法编写测试脚本，内置容错机制和操作延迟容忍功能，支持 Android、iOS、Flutter 和桌面浏览器。](https://github.com/mobile-dev-inc/maestro)

- [essentials: 支持冻结应用、自动化、google地图的pixel才有的省电模式、自定义状态栏图表、按键映射等等](https://github.com/sameerasw/essentials)

### 应用商店

- [f-droid：只上架开源app的应用商店](https://f-droid.org/)

    - [f-droid clinet](https://github.com/Droid-ify/client)

    - [fdroidclient：免费、开源的 Android 应用商店。该项目是 F-Droid 的 Android 客户端，专门收集各类开源安卓软件（FOSS）的应用商店。](https://github.com/f-droid/fdroidclient)

    - [Neo-Store: An F-Droid client with modern UI and an arsenal of extra features.](https://github.com/NeoApplications/Neo-Store)

- [AuroraStore：匿名googleplay商店](https://github.com/whyorean/AuroraStore)

- [Komi Store — Open-Source App Store for GitHub Releases](https://komistore.app/)

### 手机与电脑和其他设备交互

- [syncclipboard-mobile: 跨平台SyncClipboard 移动应用](https://github.com/Jeric-X/syncclipboard-mobile)

- [ADB ToolboX：adb gui只支持windows](https://qx.wysteam.cn/download/)


- [PC Bio Unlock：手机解锁电脑登陆界面](https://meis-apps.com/pc-bio-unlock/how-to-install)

- [Gadgetbridge：开源的安卓应用，无需官方应用即可配对和管理各种智能设备（手表、手环、耳机等）。](https://gadgetbridge.org/)

#### 投屏和管理手机

- [aya: adb gui版.支持投屏,可以监控手机cpu,内存等](https://github.com/liriliri/aya)

- [scrcpy: 投屏](https://github.com/Genymobile/scrcpy)

- [phoneport-scrcpy-gui: Free, open-source scrcpy GUI: mirror and control your Android phone from Windows, macOS or Linux. 35 ms latency, 120 fps, audio, wireless QR pairing, APK install, no root.](https://github.com/manemaidinferno/phoneport-scrcpy-gui)

- [App-Scrcpy: A scrcpy-inspired Android screen, audio, and control streaming client for Windows — built without ADB, using pure WebSocket communication.](https://github.com/Shrey113/App-Scrcpy)

- [moonlight-android：投屏(屏幕共享)客户端](https://github.com/moonlight-stream/moonlight-android)

- [QtScrcpy: 更好的scrcpy投屏](https://github.com/barry-ran/QtScrcpy)

- [escrcpy: 📱 Display and control your Android device graphically with scrcpy.](https://github.com/viarotel-org/escrcpy)

- [linkandroid：全能手机连接助手,简单 高清投屏,多设备,USB/无线连接,录屏 MP4/GIF录屏,截屏美化,命令行,强大文件管理,键盘鼠标OTG,应用管理。](https://github.com/modstart-lib/linkandroid)

- [plain-app: 在浏览器中管理你的手机。这是一款 Kotlin 开发的 Android 应用，让你可以在同一局域网内通过任意电脑上的浏览器，轻松查看和管理手机中的联系人、短信、通话记录、文件和照片，并支持屏幕镜像、远程操控、文件传输等功能。](https://github.com/plainhub/plain-app)

- [Adb-Device-Manager-2: Dual-control Android management for Windows — ADB Mode (scrcpy GUI mirroring & control) and App Mode (calls, media, notifications, Audio Cast).](https://github.com/Shrey113/Adb-Device-Manager-2)

- [droidVNC-NG: Android 远程桌面工具。这是一款专为局域网设计的远程查看和控制 Android 设备的工具，打开浏览器即可操控手机，无需 Root 权限。支持鼠标键盘操作、剪贴板共享、文件传输和屏幕缩放等功能。](https://github.com/bk138/droidVNC-NG)

- [rustdesk：跨平台远程控制](https://github.com/rustdesk/rustdesk)

- [SubnetDesk: LAN-only remote desktop based on RustDesk](https://github.com/zibo-chen/SubnetDesk)

- [nectarlink: Your Android phone and your PC, working as one. Windows, Mac and Linux. Local-first, end-to-end encrypted, no account.](https://github.com/thtbee/nectarlink)

#### 类似锤子的tnt交互

- [Android-Dex: Enable a full desktop experience from any Android device over Wi‑Fi. No root, scrcpy-powered, Flutter desktop app with wireless ADB, per‑app audio, and quick controls.](https://github.com/Shrey113/Android-Dex)

- [VoyageOS](https://voyageos.xingchencloud.top/)

#### 手机变成电脑的监控面板

- [Macro-Deck-Client-App: 可以自定义手机使其变成监控面板，从而更好的利用旧手机](https://github.com/Macro-Deck-App/Macro-Deck-Client-App)

- [phonebox: Turn an old Android phone into a customizable desk panel and touch control deck for Windows, Linux and macOS. 124 widgets and 30 templates for system stats, AI coding, media and automation, in 13 languages. USB or paired Wi-Fi. No cloud required.](https://github.com/ersinkoc/phonebox)

#### 手机变成电脑外设

- [MicYou: 变成麦克风](https://github.com/LanRhyme/MicYou)

- [AirMouse: 用手机当鼠标/键盘的极简解决方案](https://github.com/cornradio/airmouse)

#### 手机分享文件或应用给另一部手机

- [Sharing: 通过浏览器分享文件或应用给另一部手机。对方不需要安装这个app](https://github.com/Ammar64/Sharing)

### 下载器

- [gopeed: A modern download manager that supports all platforms. Built with Golang and Flutter.](https://github.com/GopeedLab/gopeed)

- [Tixati：跨平台的下载器，可以代替迅雷](https://tixati.com/)

- [Aria2Android: An Android app that allows you run aria2 on your device](https://github.com/devgianlu/Aria2Android)

- [aria2-next: 跨平台Redefining the next generation of aria2](https://github.com/AnInsomniacy/aria2-next)

- [ab-download-manager：类似idm的下载器](https://github.com/amir1376/ab-download-manager)

- [download-navi: Free and Open Source software download manager](https://github.com/TachibanaGeneralLaboratories/download-navi)

#### bt相关

- [BiglyBT-Android: BiglyBT for Android, torrent client and remote control app](https://github.com/BiglySoftware/BiglyBT-Android)

- [TorrServe: Android client for TorrServer](https://github.com/YouROK/TorrServe)

#### 支持下载各种平台的下载器

- [Seal: 🦭 Video/Audio Downloader for Android, based on yt-dlp](https://github.com/JunkFood02/Seal)

- [ytdlnis: Full-featured audio/video downloader for Android using yt-dlp](https://github.com/deniscerri/ytdlnis)

### 浏览器

- [candy-browser: Gesture-first Android browser with Material 3 Expressive design and local privacy tools](https://github.com/sk2andy/candy-browser)

### 邮箱

- [ProtonMail/android-mail: Proton Mail Android app](https://github.com/ProtonMail/android-mail)

### 编辑器

- [Xed-Editor: 内置 Termux 终端可运行 Python 和 Node.js，支持 200+ 编程语言语法高亮、自动缩进和文件管理等功能。](https://github.com/Xed-Editor/Xed-Editor)

- [Kori: AI-powered Markdown notepad built with Compose Multiplatform.](https://github.com/YangDai2003/Kori)

- [Acode：代码编辑工具](https://github.com/deadlyjack/Acode)轻量级的 Web IDE，具有即时预览、控制台和丰富的插件等特点

    ![image](./Pictures/android/Acode.avif)

- [CodeAssist: An IDE for building Android applicatons on Android.](https://github.com/tyron12233/CodeAssist)

- [opencode_mobile: opencode mobile](https://github.com/learning233/opencode_mobile)

- [VSCodroid: VS Code ported to Android — a full IDE on-the-go for developers](https://github.com/rmyndharis/VSCodroid)

- [VisioDroid Studio：面向 Android 端开发者：开项目、写代码、跑预览、配环境、接 AI，一套流程直接在移动设备上完成。](https://vds.toolx.top)

#### markdown编辑器

- [joplin: 跨平台markdown编辑器](https://github.com/laurent22/joplin)

- [MarkNote: An open sourced markdown note-taking application for Android.](https://github.com/Shouheng88/MarkNote)

### 多媒体相关

#### 阅读器

- [ReadAny：桌面端 + 安卓端的电子书阅读工具，自带 AI 功能、语音朗读和多端同步。](https://github.com/codedogQBY/ReadAny)

- [anx-reader：这是一款用 Flutter 编写的电子书阅读软件，它免费且没广告，支持 WebDAV 同步电子书、笔记和阅读进度，适用于 Android 手机和平板电脑。](https://github.com/Anxcye/anx-reader)

- [readest：沉浸式的电子书阅读器。这是一款为热爱阅读的用户量身打造的阅读软件，将极简设计与强大功能融合，为你带来专注、沉浸的阅读体验。它基于 Next.js 和 Tauri 开发，支持跨平台运行，现已支持 macOS、Windows、Linux 和 Web 平台，未来还将推出 iOS 和 Android 版本，实现真正的全平台覆盖](https://github.com/readest/readest)

- [阅读](https://github.com/gedoor/MyBookshelf)

- [siyuan: 思源笔记](https://github.com/siyuan-note/siyuan)

- [legado-with-MD3: 使用 Material Design 3 全新设计的阅读 3.0](https://github.com/HapeLee/legado-with-MD3)


- [oblivion-desktop: Oblivion Desktop - Unofficial Warp Client for Windows/Mac/Linux](https://github.com/bepass-org/oblivion-desktop)

- [anx-reader: Featuring powerful AI capabilities and supporting various e-book formats, it makes reading smarter and more focused.](https://github.com/Anxcye/anx-reader/tree/develop)

- [read-aware: 跨平台An ebook reader with a self-evolving agent: it remembers your reading across books, and plugins extend the reader and the agent alike.](https://github.com/ahpxex/read-aware)

#### rss订阅

- [ReadYou：rss订阅](https://github.com/Ashinch/ReadYou)

- [FocusReader：rss订阅](https://github.com/allentown521/FocusReader)

- [capyreader: A smallish Android RSS reader](https://github.com/jocmp/capyreader)

- [Folo: 聚合阅读器，有点类似于rss](https://github.com/RSSNext/Folo)

#### 图片相关

- [ShowcaseApp: 相册。支持webdav功能](https://github.com/mrjoechen/ShowcaseApp)

- [aves: 相册](https://github.com/deckerst/aves)

- [ImageToolbox：Android 设计的图像编辑工具。它完全免费，支持批量处理、滤镜、背景移除、尺寸调整和裁剪等多种功能。](https://github.com/T8RIN/ImageToolbox)

- [RealSR-NCNN-Android: ai图片放大](https://github.com/tumuyan/RealSR-NCNN-Android)

- [EmojiFace: 将人脸替换成表情包](https://github.com/Steve-Mr/EmojiFace)

#### 视频播放器

- [tvbox手机版](https://github.com/XiaoRanLiu3119/TVBoxOS-Mobile)

- [my-tv-0: 我的電視·〇 電視視頻播放軟件，可以自定義視頻源](https://github.com/lizongying/my-tv-0)

- 直播源

    - [iptv-org/iptv: Collection of publicly available IPTV channels from all over the world](https://github.com/iptv-org/iptv)

    - [fanmingming/live: ✯ 可直连访问的电视/广播图标库与相关工具项目 ✯ 🔕 永久免费 直连访问 完整开源 不断完善的台标 支持IPv4/IPv6双栈访问 🔕](https://github.com/fanmingming/live)
    - [suxuang/myIPTV: 【典藏版】高清直播源涵盖几乎所有卫视节目，内置完美台标加节目预告](https://github.com/suxuang/myIPTV)

- [dart_simple_live：一个 APP 上看各种主流直播平台](https://github.com/xiaoyaocz/dart_simple_live)

- [AfuseKt：视频播放器](https://github.com/AttemptD/AfuseKt-release)支持协议：Alist，SMB，Webdav，Emby（直连），Local，jellyfin（直连），阿里网盘

- [xbmc：kodi服务端](https://github.com/xbmc/xbmc)
- [Kore：kodi客户端](https://github.com/xbmc/Kore)

- [jellyfin-android：jellyfin视频服务的客户端](https://github.com/jellyfin/jellyfin-android)

    - [jellyfin-androidtv：电视客户端](https://github.com/jellyfin/jellyfin-androidtv)

- [nextplayer: An Android native video player](https://github.com/anilbeesetti/nextplayer)

- [Ghosten-Player: 一个视频播放器，支持网盘直连、元数据刮削、IPTV、文件管理等 / A video player that supports direct connection to network disk, metadata scraping, IPTV, file management, etc.](https://github.com/GhostenEditor/Ghosten-Player)

- [debrify: 跨平台支持多种视频源的播放器，如webdav、pikpak、emby、jellyfin、iptv、youtube等](https://github.com/varunsalian/debrify)

- [only_player: 增强的 Android 视频播放器。支持webdab、smb、ftp](https://github.com/Kindness-Kismet/only_player)

##### 基于mpv的修改版

- [mpv-android: 官方的mpv](https://github.com/mpv-android/mpv-android)

- [mpvRex: A modern Android video player powered by libmpv, built with Jetpack Compose.](https://github.com/sfsakhawat999/mpvRex)

- [mpvEx: A beautiful media player for android, based on mpv-android and built with Jetpack Compose. Forked from mpvKt](https://github.com/marlboro-advance/mpvEx)

    - [mpvEx-CN: 此项目是mpvEx的个人汉化项目（与官方无任何直接关系），具体信息请看README文件](https://github.com/azxcvn/mpvEx-CN)

- [NextPlayerCloud/NextPlayerCloud：neoplayer这是一个将 OpenList 与 MPV 播放器完美结合的本地播放解决方案，支持挂载各种云盘（阿里云盘、OneDrive、Google Drive、WebDAV、SMB 等），实现高速、流畅、无广告的本地化播放体验。](https://github.com/NextPlayerCloud/NextPlayerCloud)

- [mpv-android-anime4k: 这是一个基于MPV播放器，核心特色是开源实现 Anime4K 实时超分算法，针对动漫/动画/番剧视频风格进行优化，显著提升低分辨率动漫的观看体验。支持WebDAV和b站番剧等功能](https://github.com/azxcvn/mpv-android-anime4k)
##### 剪辑

- [LibreCuts: LibreCuts is a free, open-source video editor for Android that prioritizes simplicity and efficiency.](https://github.com/tharunbirla/LibreCuts)

#### 音乐播放器

- [PixelPlayer: 高颜值多功能的 Android 音乐播放器。这是一款本地优先、注重隐私的 Android 音乐播放器，拥有美观的 Material You 动态主题 ，界面可随专辑封面或手机壁纸自动变化，支持歌词显示、自定义歌曲过渡、桌面小部件、投屏播放、听歌统计等功能。](https://github.com/theovilardo/PixelPlayer)

- [PureMusic（棉花音乐）：音乐播放器。支持本地歌曲、百度网盘、阿里云盘、WebDAV、GoogleDrive、OneDrive、Dropbox等网盘歌曲播放，支持Plex、Emby、Jelly、Subsonic媒体服务器。](https://github.com/pure-music/PureMusic)

- [StreamMusic（音流）：音乐播放器。支持 Android、iOS、MacOS、Windows 平台的 Subsonic/Navidrome/Jellyfin/Emby/AudioStation/Plex 客户端。](https://github.com/gitbobobo/StreamMusic)

- [harmonoid: 🎵 Plays & manages your music library. Looks beautiful & juicy. Available for Windows, GNU/Linux, macOS, Android & iOS.](https://github.com/harmonoid/harmonoid)

- [SaltPlayerSource: 椒盐音乐](https://github.com/Moriafly/SaltPlayerSource)

##### 基于平台源的音乐播放器

- [LastWave-Native: 支持youtube源。A High-Resolution Lossless Music Streaming & Player with Real-Time Synced Lyrics & Smart Discovery for Android, built with Material 3 Expressive design.](https://github.com/Clash-Projects/LastWave-Native)

- [vivi-music: Vivi-Music is an expressive Material 3–based YouTube Music client for Android.](https://github.com/vivizzz007/vivi-music)

- [MusicFree：音乐播放器。通过插件可以播放各大平台的音乐](https://github.com/maotoumao/MusicFree)
    - 插件：https://gitee.com/maotoumao/MusicFreePlugins/raw/master/plugins.json

- [musicxx: 拟声。音乐播放器，通过插件可以播放各大平台的音乐，支持各种网盘和webdav](https://github.com/coolight7/musicxx)

- [lx-music-mobile: 一个基于 React native 开发的音乐软件](https://github.com/lyswhut/lx-music-mobile)
    - [lx-music-source: 洛雪音乐源](https://github.com/pdone/lx-music-source)

- [NeriPlayer:简易多平台音视频聚合流媒体播放器 🎵。整合 网易云音乐 与 Bilibili 、qq音乐、youtube的 在线内容，并提供 流媒体缓存、应用内下载、本地导入、本地歌单管理、 可选 GitHub 私有仓库同步 等能力。](https://github.com/cwuom/NeriPlayer)

- [AlgerMusicPlayer: 一个跨平台第三方音乐播放器、本地服务、桌面歌词、音乐下载、远程控制](https://github.com/algerkong/algermusicplayer)

- [FuoEvolve: 跨平台的第三方音乐播放器，支持多种源](https://github.com/feeluown/FuoEvolve)

- [ZMusic: 网易云音乐第三方。基于NetEasyMusicNodeJS,我们提供在线服务供无成本使用,但是服务器算力宽带有限,体验可能会不佳,支持Android,Windows,Linux](https://github.com/AboutUip/ZMusic)

##### 音乐下载

- [HotDownloader: 基于 Tauri 2 和 Vue 3 的跨平台音乐下载工具，支持桌面端（Windows/macOS/Linux）与 Android 端。](https://github.com/lerdb/HotDownloader)

#### 动漫追番

- [Kazumi: 基于自定义规则的番剧采集APP，支持流媒体在线观看，支持弹幕，支持实时超分辨率。](https://github.com/Predidit/Kazumi)

- [animeko: 集找番、追番、看番的一站式弹幕追番平台，云收藏同步 (Bangumi)，离线缓存，BitTorrent，弹幕云过滤。100% Kotlin/Compose Multiplatform](https://github.com/open-ani/animeko)

#### 漫画

- [jasmine: A comic browser，support Android / iOS / MacOS / Windows / Linux.](https://github.com/ComicSparks/jasmine)

#### 视频压缩

- [Compressor: Lightning fast, ad free, super lightweight native video compressor for Android](https://github.com/JoshAtticus/Compressor)

### 应用管理

- [AppManager](https://github.com/MuntashirAkon/AppManager)

- [Inure](https://github.com/Hamza417/Inure)

- [Hail：冻结应用](https://github.com/aistra0528/Hail)

- [AppOps：权限管理](https://github.com/RikkaApps/App-Ops-issue-tracker/releases/tag/files)

- [island：应用隔离、分身](https://play.google.com/store/apps/details?id=com.oasisfeng.island)

- [幸运破解器：破解](https://www.luckypatchers.com/)

- [Pensum: android的windows任务管理器](https://github.com/troikoss/Pensum)

#### android四大组件

- [（写轮眼）论坛](https://bbs.letitfly.me/)

- [LibChecker：查看应用的四大组件等](https://github.com/LibChecker/LibChecker)

- [blocker：一键关闭广告相关的四大组件](https://github.com/lihenggui/blocker)

- [Thanox：需要xposed或magisk安装。可以修改四大组件](https://github.com/Tornaco/Thanox)
    - [官方文档](https://tornaco.github.io/Thanox-Docs/zh/)
### 文件相关

- [ZenConverter: 文件格式转换。支持图片、视频、音频、pdf、docx文档等](https://github.com/Jasonzhu1207/ZenConverter)

#### 文件管理器

- [np管理器：模仿mt文件管理器](https://github.com/githubXiaowangzi/NP-Manager)

- [gander: 用来查看各种文件的内容，支持PDF, Word, Excel, PowerPoint, photos, video, audio, Markdown and code。](https://github.com/mokshablr/gander)

- [MaterialFiles：文件管理器](https://github.com/zhanghai/MaterialFiles)

- [mixplorer](https://mixplorer.com)

- [Fylo：material 3 expressive ui。支持几何方块显示文件夹占用多少空间、文件转换格式、图片大码、视频导出音轨等各种功能](https://play.google.com/store/apps/details?id=com.aeroloom.fylofilemanager&hl=en)

- [filestash：跨平台一个网页版的文件管理器，支持 S3、FTP、WebDAV、Git、Mysql、Backblaze 等各种协议和云服务。](https://github.com/mickael-kerjean/filestash)
    - [fdrive: Universal File Sync](https://github.com/mickael-kerjean/fdrive)

- [AnExplorer: 📁 Another Android Explorer ( File Manager ) is an All-in-One Open source file manager. AnExplorer File Manager (File Explorer) is designed for all android devices including Phones, Phablets, Tablets, Chromecast, Wear OS, Android TV and Chromebooks. It's a fully designed with Material guidelines by Google.](https://github.com/1hakr/AnExplorer)

- [AmazeFileManager: Material design file manager for Android](https://github.com/TeamAmaze/AmazeFileManager)

- [Prism-File-Explorer: A modern, feature-rich, and lightweight file manager for Android, built entirely with Kotlin and Jetpack Compose.](https://github.com/Raival-e/Prism-File-Explorer)

- [ZenFile: 一款现代化、精美、丰富的安卓文件管理器。支持FTP, SFTP, WebDAV, SMB/LAN](https://github.com/l930203811/ZenFile)

#### 云盘webdav相关

- [AListLite：openlist（alist社区版，alist已经被收购）服务端](https://github.com/LeoHaoVIP/AListLiteAndroid)

- [AListFlutter：alist服务端和客户端，局域网视频观看](https://github.com/jing332/AListFlutter)

    - [在下莫老师：旧手机变网盘！无需代码，在手机上快速部署Alist](https://www.bilibili.com/video/BV1vq421c7kW)

- [AlistClient：alist客户端](https://github.com/BFWXKJGS/AlistClient)

- [Emby服务端](https://emby.media/server-android.html)

- [蜗牛云盘](https://github.com/liupan1890/aliyunpan/issues/901)

- [clouddrive：云盘管理](https://github.com/cloud-fs/cloud-fs.github.io/releases)

- [diubangNASServer：一款安卓端的手机APP，可以将安装手机变为轻量级NAS，与DiuBangNAS客户端配套使用。](https://github.com/DianDanHuaJuan/diubangNASServer_Android)
- [DiuBangNASClient: 与DiuBangNAS服务端配套使用的安卓应用。](https://github.com/DianDanHuaJuan/DiuBangNASClient)

#### 文件加密

- [Lockify：表面是个计算器，输入密码就可以查看加密文件](https://getlockifyapp.com/)

#### 文件互传、远程控制

- [unison：intel的手机电脑消息、文件传输]()

- [localsend：文件互传](https://github.com/localsend/localsend)

- [lightningvine-docs: 闪电藤是基于LocalSend的二次开发产品，在原有局域网文件传输基础上，增加了webdav传输和云传输的能力，是一个万能的文件传输助手。](https://github.com/cmlanche/lightningvine-docs)

- [LANChat: 一款支持文件传输的跨平台局域网聊天软件，用Rust编写。A cross-platform LAN chat software that supports file transfer, written in Rust.](https://github.com/cap153/LANChat)

- [snapdrop-android: pairdrop客户端](https://github.com/fm-sys/snapdrop-android)

- [kdeconnect：文件传输、剪切板同步、远程控制等](https://github.com/KDE/kdeconnect-android)

- [deltachat-android: 非局域网文件互传，同时也是聊天软件](https://github.com/deltachat/deltachat-android)

- [connectbot: ssh](https://github.com/connectbot/connectbot)

#### 数据清理

- [sdmaid](https://github.com/d4rken-org/sdmaid-se)

#### 数据、文件、图片备份等

- [Android-DataBackup：数据备份](https://github.com/XayahSuSuSu/Android-DataBackup)

- [Neo-Backup](https://github.com/NeoApplications/Neo-Backup)

- [immich：照片和视频的备份解决方案](https://github.com/immich-app/immich)

- [Nextcloud：私人云盘](https://github.com/nextcloud/android)

    - [memories：Nextcloud的照片管理](https://github.com/pulsejet/memories)

- [syncthing：文件同步](https://github.com/syncthing/syncthing-android)

#### 文件格式转换

- [ZenConverter: 开源的安卓文件格式转换工具。这是一款无广告、免费的 Android 文件格式转换工具，所有转换都在手机本地完成，文件无需上传到服务器，支持音视频、图片、PDF、字体和字幕等文件。](https://github.com/Jasonzhu1207/ZenConverter)

### 游戏相关

- [Game-Hub: A simple launcher with material 3 expressive ui for all your games.](https://github.com/FeDeveloper95/Game-Hub)

### 网络相关

- [WiFiAnalyzer：WiFi 分析工具](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer)

- [tailscale：WireGuard vpn](https://github.com/tailscale/tailscale-android)

- [session：加密通信](https://github.com/oxen-io/session-android)

- [network_proxy_flutter：支持手机端的免费抓包工具](https://github.com/wanghongenpin/network_proxy_flutter)

- [proxypin: 跨平台抓包gui](https://github.com/wanghongenpin/proxypin)

- [afwall：对每个应用的iptable gui版](https://github.com/ukanth/afwall)

- [traffic-light: 简的 Android 流量监控应用。这是一款免费开源、体积小且无广告的 Android 网络流量监控工具，支持状态栏显示实时网速、历史数据和应用级流量统计等功能。](https://github.com/leekleak/traffic-light)

#### DNS相关

- [adns: A lightweight DNS-based ad blocker for Android with NextDNS built in](https://github.com/eyalm2000/adns)
- [rethink-app: DNS over HTTPS / DNS over Tor / DNSCrypt client, WireGuard proxifier, firewall, and connection tracker for Android.](https://github.com/celzero/rethink-app)

#### 代理工具

- [sing-box](https://github.com/SagerNet/sing-box/releases)

- [hiddify-app: Multi-platform auto-proxy client, supporting Sing-box, X-ray, TUIC, Hysteria, Reality, Trojan, SSH etc. It’s an open-source, secure and ad-free.](https://github.com/hiddify/hiddify-app)

- [NekoBoxForAndroid: NekoBox for Android / sing-box / universal proxy toolchain for Android](https://github.com/MatsuriDayo/NekoBoxForAndroid)

- [v2rayNG: A V2Ray client for Android, support Xray core and v2fly core](https://github.com/2dust/v2rayNG)

- [karing: Simple & Powerful proxy utility, Support routing rules for clash/sing-box](https://github.com/KaringX/karing)

- [ProtonVPN/android-app: Official ProtonVPN Android app](https://github.com/ProtonVPN/android-app)

##### clash

- [ClashMetaForAndroid: A rule-based tunnel for Android.](https://github.com/MetaCubeX/ClashMetaForAndroid?utm_source=chatgpt.com)

- [FlClash: A multi-platform proxy client based on ClashMeta,simple and easy to use, open-source and ad-free.](https://github.com/chen08209/FlClash)

- [clashmi: Clash Mihomo for iOS/MacOS/Android/Windows/Linux](https://github.com/KaringX/clashmi)

### 查看和修改硬件参数

- [cpu-info: CPU Info is a multiplatform application which provides information about device hardware and software](https://github.com/kamgurgul/cpu-info)

### 安全渗透工具

- [Kali NetHunter App Store - Android App Repository for Penetraton Testing and Forensics](https://store.nethunter.com/packages/com.offsec.nethunter/)

- [ANDRAX-Mobile-Pentest-1: ANDRAX Advanced Penetration Testing Platform for Android Smartphones](https://github.com/noraj/ANDRAX-Mobile-Pentest-1)

### 虚拟机

- [Virtual Master：虚拟大师](https://www.virtualmaster.app/)

- [DroidVM: 利用高通的Gunyah虚拟技术，开启虚拟机。目前只支持骁龙8 elite以上的的处理器](https://github.com/droid-vm/droidvm)

### 手机运行linux系统

- [tiny_container: Click-to-run debian 13 with desktop environment on android!](https://github.com/Cateners/tiny_container)

- [linuxdeploy: Install and run GNU/Linux on Android](https://github.com/meefik/linuxdeploy)

- [Use Linux Anywhere - UserLAnd](https://userland.tech/)

- [Linux-Dsu: 安卓运行Ubuntu终端和Dsu一体化](https://github.com/hetianming/Linux-Dsu)

### 隐藏检查

- [root等隐藏检查app清单](https://github.com/rushiranpise/detection)

- [NativeDetector：牛头人](https://github.com/Dr-TSNG/NativeDetector)

- [ApplistDetector：隐藏检测（英文）](https://github.com/Dr-TSNG/ApplistDetector)

- [ruru：隐藏检测（中文）](https://github.com/byxiaorun/Ruru/releases)

### 游戏相关

- [小马模拟器：小鸡模拟器代替品](https://www.ponyemu.com/)

- [ppsspp：psp模拟器](https://github.com/hrydgard/ppsspp)

- [Winlator：使用 Wine 和 Box86/Box64 来运行 Windows 应用和游戏](https://github.com/brunodev85/winlator/releases/download/v5.1.0/Winlator.Development.apk)

- [Lemuroid：游戏机模拟器](https://github.com/Swordfish90/Lemuroid)
    - [Lemuroid游戏ROM](https://www.emulatorgames.net/roms/)

- [nx2android: switch游戏原生安卓版](https://github.com/shirai91/nx2android)

- [quiver-launcher: 跨平台A modern launcher for downloading, installing, and running apps from GitHub and GitLab releases. With a personal library, community catalog subscriptions, and flexible filtering.](https://github.com/QuiverLauncher/quiver-launcher)

- [DroidDeck: DroidDeck brings the SteamOS experience to Android](https://github.com/Droid-Deck/DroidDeck)

### 浏览器

- [BetterVia: 让Via变得更好 / Make Via Better](https://github.com/JiGuroLGC/BetterVia)

- [cromite: 支持chrome插件的手机浏览器](https://github.com/uazo/cromite)

### 聊天软件

- [simplex-chat/simplex-chat: SimpleX - the first messaging network operating without user identifiers of any kind - 100% private by design! iOS, Android and desktop apps 📱!](https://github.com/simplex-chat/simplex-chat)

### 健身相关

- [openGym: Open-source gym & body-weight tracker, now in the App Store (iPhone + Apple Watch) and as an Android APK. Plan routines, log workouts, see which muscles are trained, import from Strong/Hevy/FitNotes. Self-host it or use it on the phone alone.](https://github.com/DuarteSantos8/openGym)

### 第三方客户端


- [NewPipe：youtube开源版，可以按时间顺序浏览up的视频](https://github.com/TeamNewPipe/NewPipe)

- [Flow: A modern, feature-rich YouTube and YouTube Music client with local recommendation for Android built with Jetpack Compose](https://github.com/A-EDev/flow)

- [zhihu-plus-plus: 去广告、占用低、AI大模型powered的新时代知乎安卓端体验。](https://github.com/zly2006/zhihu-plus-plus)

- [olib-mobile: zlibrary第三方客户端](https://github.com/shiyi-0x7f/olib-mobile)

- [JKVideo: 高颜值的第三方 B 站 React Native 客户端，支持安卓、H5、iOS | Bilibili-like app with DASH playback, danmaku, WBI sign & live streaming](https://github.com/tiajinsha/JKVideo)

- [pure_live_TV: 跨平台。纯粹直播:哔哩哔哩/虎牙/斗鱼/快手/抖音/网易cc/M38自定义源应有尽有。](https://github.com/liuchuancong/pure_live_TV)

- [qplayer: 一个界面由 QML 渲染的跨平台网易云音乐播放器](https://github.com/TIMER-err/qplayer)

- [NewPipe：youtube客户端，免广告、免登陆订阅、有下载功能、免会员观看](https://github.com/TeamNewPipe/NewPipe)

- [bilibili-client-software-collection: 第三方开源B站客户端收集。包括tv、pc、手表、浏览器插件](https://github.com/oldsento/bilibili-client-software-collection#1)

- [PiliPlus: 使用Flutter开发的BiliBili第三方客户端](https://github.com/bggRGjQaUbCoE/PiliPlus)

    - [PiliNara: 基于PiliPlus进行修改的,做了一些自用的改动.](https://github.com/nlsdt/PiliNara)

- [WikiReader: 无干扰阅读维基百科页面](https://github.com/nsh07/WikiReader)

- [Echo-Music: An YouTube Music Client](https://github.com/EchoMusicApp/Echo-Music)

- [md3Music: 酷狗概念版 第三方音乐播放器 Flutter + Rust](https://github.com/zzyoxml/md3Music)

### 美化

- [LockscreenWidgets：自定义小组件，可以在一个框内通过移动切换小组件](https://github.com/zacharee/LockscreenWidgets)

### ai

- [chatbox：支持各种llm大模型的客户端](https://github.com/Bin-Huang/chatbox)

- [rikkahub: 支持各种llm大模型的客户端](https://github.com/rikkahub/rikkahub)
- [LastChat: A Fork of Rikkahub with an overhauled UI and feature additions](https://github.com/Cocolalilal/LastChat)

- [google-ai-edge/gallery: Google AI Edge 团队开源，旨在让用户能够在手机设备上轻松运行和测试 Edge AI 模型。它开箱即用、轻松切换模型，模型加载后可离线体验 AI 能力，支持多轮对话、图像问答、实时显示模型性能和提示词实验室等功能。](https://github.com/google-ai-edge/gallery)

- [maid：支持部署离线下载的大模型，支持api key调用（包括兼容openai格式的api），支持调用电脑部署的ollama](https://github.com/Mobile-Artificial-Intelligence/maid)
    - [（视频）zxdorro：【Ai教程】手机可以直接跑最新的Qwen2.5大模型？最简单的三种使用方法一个APP搞定](https://www.bilibili.com/video/BV1G7tQehEBE)

- [ChatterUI：支持部署离线下载的大模型，支持api key调用（包括兼容openai格式的api），支持调用电脑部署的ollama，支持语音回答](https://github.com/Vali-98/ChatterUI)
    - [（视频）zxdorro：【Ai教程】手机本地运行大模型新方法 Qwen2.5演示](https://www.bilibili.com/video/BV1PPxCeHEFD)

- [pocketpal-ai：手机部署大模型的app](https://github.com/a-ghorbani/pocketpal-ai)
    - [（视频）在下莫老师：手机电脑都能用，DeepSeek本地部署指南！](https://www.bilibili.com/video/BV1RJN3e4ETj)
- [SummaryExpressive: 总结YouTube, BiliBili, articles, images and documents with AI/LLM](https://github.com/kid1412621/SummaryExpressive)

- [local-dream:在 Android 设备上运行 Stable Diffusion。这是一款专为 Android 用户打造的本地 Stable Diffusion AI 绘画应用，完全离线运行，兼容高通骁龙 NPU、CPU 和 GPU，支持文生图、图生图和图片修复等功能。](https://github.com/xororz/local-dream)

- [roubao: 开源的 AI 手机自动化助手。这是一款开源的 Android AI 手机自动化助手，无需电脑即可让用户通过自然语言指令操控手机自动完成任务。它基于视觉语言模型识别屏幕截图，结合委托执行或 GUI 自动化，能够完成复杂的 App 交互任务。](https://github.com/Turbo1123/roubao)

- [happy: 用手机操控 Claude Code 和 Codex。这是一款可以远程操作 Claude Code 或 Codex 的工具，让你随时随地通过手机查看和远程控制 AI 编程助手，提供了 iOS、Android 和 Web 客户端。](https://github.com/slopus/happy)

- [CCTV-Smartphone-AI-Monitoring: 将闲置的手机当作监控，并支持ai识别等功能。](https://github.com/suzuran0y/CCTV-Smartphone-AI-Monitoring)

- [paseo: 随时随地管理多个 AI 编程助手的平台。这是一款专为 Claude Code、Codex 和 OpenCode 打造的统一管理平台，提供 iOS、Android、桌面端、Web 和 CLI 等客户端，支持语音控制、跨设备协同和隔离开发等功能。](https://github.com/getpaseo/paseo)

#### agent

[dsh-Go: dsh-go — DeepSeek Harness 装进口袋：手机本机运行，也能遥控你的电脑。](https://github.com/ccch1mneyyy/dsh-go)

##### openclaw

- [ZeroClaw-Android: Run AI agents 24/7 on your Android phone. Native Rust core, 25+ providers (OpenAI, Claude, Gemini, Groq, DeepSeek, Ollama), encrypted key storage, plugin browser, Material You UI. Self-hosted alternative to Mac Mini setups. MIT licensed.](https://github.com/Natfii/ZeroClaw-Android)

- [JVS Claw：阿里的手机版openclaw](https://jvs.wuying.aliyun.com/)

- [openclaw-android: ：在 Android 上运行 OpenClaw。该项目提供两种在 Android 手机上运行 OpenClaw 智能体平台（非客户端）的方式。可通过 Termux 安装 glibc 动态链接器直接部署 Linux 二进制文件，也可通过直接安装打包好的 Android 应用实现一键安装 OpenClaw，后者不需要安装 Termux。](https://github.com/AidanPark/openclaw-android)

- [OPPO-Mente-Lab/X-OmniClaw: an edge-native Multimodal Android Agent that integrates multimodal perception, memory and action · GitHub](https://github.com/OPPO-Mente-Lab/X-OmniClaw)
#### 编排工具

- [orca: 跨平台agent终端](https://github.com/stablyai/orca)

# 刷机

- [xda](https://www.xda-developers.com/)

- [miui下载](https://xiaomifirmwareupdater.com/)
- [miui下载](https://xiaomirom.com/series/)
- [miui下载：小米社区](https://web.vip.miui.com/page/info/mio/mio/detail?postId=18371653&fromPathname=mioSingleBoard&app_version=dev.20051)

- [pixelexperience](https://get.pixelexperience.org/)

- [进击的Coder：手把手教你搭建完美的 Android 搞机/逆向环境]()

- 查看是否是vbmeta分区
    ```sh
    # 有vbmeta, vbmeta_a, or vbmeta_b,代表是vbmeta分区
    adb shell ls -l /dev/block/by-name
    ```

- 9008驱动安装

    - [高通9008驱动下载](https://www.mediafire.com/file/us1ffpw4i86j3v1/Qualcomm_QDLoader_HS-USB_Driver_Setup.rar/file)

    - [qpst下载](https://qpsttool.com/qpst-tool-v2-7-496)

    ```sh
    # 未解锁bootloader的收紧，重启进9008
    adb reboot edl
    fastboot oem edl
    ```

## 解bl锁和root相关

- [ghostlock-app: 解bl锁](https://github.com/YuKongA/ghostlock-app)

- [KSuRoot: KSuRoot 3.0 — 基于 CVE-2026-43499(GhostLock) 的一键 KernelSU 提权工具。新增「载荷构建」：用本机 boot.img 解析内核偏移并打出适配本机的载荷（通用方案 / vivo 专用）；内核 6.6+ 免 ADB；内置载荷固定上游 v1.0.0。Mod by hmascs](https://github.com/hmascs/KSuRoot)
    - [（视频）左手GhostLock，右手KSuRoot，一键Root 不是梦【搞机纪年】](https://www.bilibili.com/video/BV1spem6aEGa)

- [Payload-Dumper-Android: 对系统包提取boot.img等文件](https://github.com/rajmani7584/Payload-Dumper-Android)

## 刷入recovery、magisk、lsposed

- 步骤

    - 1.解锁bootloaders

    - 2.root

    - 3.刷入第三方recovery

        - [twrp官网下载](https://twrp.me/Devices/)
        - [orangefox官网](https://orangefox.download/zh-CN)
        - [Xiaomi Mi 10 PBRP Recovery](https://xdaforums.com/t/xiaomi-mi-10-pbrp-recovery.4664760/)

        - fastboot安装
        ```sh
        # 重启进fastboot
        adb reboot bootloader

        # 查看设备
        fastboot devices

        # 关闭avb分区。vbmeta.img需要从rom中提取
        fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img

        # 刷入twrp
        fastboot flash recovery twrp-3.7.0_12-0-umi.img

        # 重启进recovery
        fastboot reboot recovery
        ```

        - 免刷进twrp
        ```sh
        fastboot boot twrp-3.7.0_12-0-umi.img
        ```

        - `adb shell`安装（需要root）
        ```sh
        su
        dd if=/sdcard/twrp.img of=/dev/block/bootdevice/by-name/recovery
        ```

        - 如果data分区挂载失败，会找不到刷机包。需要格式化data

    - 4.[Apatch](https://github.com/bmax121/APatch)

        - [派大宝UI：速通全新内核级ROOT方案APatch，隐藏效果堪比KSU](https://www.bilibili.com/list/watchlater?bvid=BV1wb4y1P74d)
            - android13以上版本的，APatch刷`boot.img`文件，而面具需要刷的是`init_boot.img`
            ```sh
            # 刷入修补后的boot.img文件
            fastboot flash boot ./apatch_patched_10763_0.10.7_vneh.img

            # 重启手机
            fastboot reboot
            ```

    - 4.[KernelSU](https://github.com/tiann/KernelSU)
        - [ReSukiSU: A KernelSU based root solution for Android](https://github.com/ReSukiSU/ReSukiSU)
        - [KernelSU-KoWSU: personal fork, focused on lkm](https://github.com/deepongi-labs/KernelSU-KoWSU)

        - [小米开源的kernel列表](https://github.com/MiCode/Xiaomi_Kernel_OpenSource)

        - [派大宝UI：【Root玩机】KernelSU 内核root刷入教程](https://www.bilibili.com/video/BV1dm4y1h7Py)
            - 下载文件

                - boot-gz.img.gz后续的文件为联发科机型；boot.img.gz为高通

                - 内核要选择与文件名相同的版本

                    - 官方没有提供kernel版本（5以前），需要自己编译

                        - [[系统进阶指南 Vol.5]KernelSU旧内核编译实践教程](https://www.bilibili.com/video/BV1cX4y127gQ)

            - 文件解压后为boot.img文件，通过fastboot刷入即可

                - magisk模块会自动加载，由于kernelsu是基于kernel的root，可以完美隐藏root，因此fastboot刷入前记得移除shamiko等模块

    - 4.[magisk](https://github.com/topjohnwu/Magisk)

        - 4.[Magisk Delta](https://github.com/HuskyDG/magisk-files/releases)

            - delta版和普通版是可以随意切换的，在magisk授予root后，打开根据提升进行修复，选“直接安装（推荐）”选项即可

                - 切换前：由于delta版使用超级用户列表管理root权限，没有隐藏列表，因此记得移除shamiko模块

                    - 开启“强制使用超级用户列表”，更好的隐藏root

        - 更新magisk时，如果使用了隐藏改名为Settings记得取消

        - [Magisk模块列表](https://github.com/Magisk-Modules-Repo)

        - [Magisk和xposed模块资源分享](https://magisk.suchenqaq.club/)

        - [MMRL：magisk、kernelSU、APatch的模块管理](https://github.com/DerGoogler/MMRL)

        - 隐藏：

            - [Zygisk-Assistant：隐藏root](https://github.com/snake-4/Zygisk-Assistant)
            - [MagiskHide：隐藏root](https://github.com/HuskyDG/MagiskHide/releases/download/v1.10.3/magiskhide-release.zip)
                - 不依赖`zygisk`，与shamiko冲突
            - [shamiko：隐藏root](https://github.com/LSPosed/LSPosed.github.io/releases)

            - [safetynet-fix魔改版：隐藏bootloader锁](https://github.com/PaperStrike/safetynet-fix/releases)

            - 注意：数据人民币app会残留未隐藏时检测的数据，记得清除全部数据

        - [ZygiskNext：替换内置的zygisk](https://github.com/Dr-TSNG/ZygiskNext)
        - [ReZygisk: 替换内置的zygisk](https://github.com/PerformanC/ReZygisk)
        - [NeoZygisk: 替换内置的zygisk](https://github.com/JingMatrix/NeoZygisk)

        - [liveboot：magisk模块版。修改开机启动动画为显示logcat、dmensg](https://github.com/symbuzzer/livebootmodule)

        - [ssh服务器](https://github.com/Magisk-Modules-Repo/ssh)
        - [universal-gms-doze：减少google play服务耗电](https://github.com/gloeyisk/universal-gms-doze)

        - [lamda：逆向及自动化的辅助框架](https://github.com/rev1si0n/lamda)

        - [uperf：调度](https://github.com/yc9559/uperf)
        - [FingerprintPay：指纹支付](https://github.com/eritpchy/FingerprintPay)
        - [Fingerface：面部识别](https://github.com/topjohnwu/Fingerface)

        - [Xray4Magisk：xray core](https://github.com/Asterisk4Magisk/Xray4Magisk)

        - [ZygiskFrida](https://github.com/lico-n/ZygiskFrida)

    - 5.xposed

        - [LSPosed](https://github.com/LSPosed/LSPosed)
            - 使用 暗码 `*#*#lsposed#*#*` 可以启动寄生管理器。

        - [Vector: Modern Xposed Framework](https://github.com/JingMatrix/Vector)
            > LSPosed的作者弃坑后，另有人接手的LSPosed

        - [xposed模块列表](https://github.com/Xposed-Modules-Repo)
        - [xposed模块列表](https://modules.lsposed.org/)

        - [核心破解：降级安装](https://github.com/LSPosed/CorePatch)
        - [Hide-My-Applist：隐藏xposed](https://github.com/Dr-TSNG/Hide-My-Applist)

        - [解除地区限制](https://github.com/Xposed-Modules-Repo/cn.cyanc.xposed.noregionlimits)
        - [虚拟定位](https://github.com/Lerist/FakeLocation)
        - [上帝模式（类似ublock那样屏蔽广告的方式，屏蔽app的组件）](https://github.com/kaisar945/Xposed-GodMode)

        - [微x/Qx模块](https://github.com/Xposed-Modules-Repo/com.fkzhang.wechatxposed)
        - [MaskWechat：隐藏微信聊天记录](https://github.com/Mingyueyixi/MaskWechat)
        - [微密友 - 隐藏微信好友](https://github.com/Xposed-Modules-Repo/wx.myfriends)
        - [修改微信聊天页面信息](https://github.com/pwh-pwh/wxrecordread)
        - [微信群消息助手](https://github.com/zhudongya123/WechatChatRoomHelper)

        - [TSBattery：使 QQ、TIM、微信 变得更省电](https://github.com/fankes/TSBattery)
        - [解除网易云](https://github.com/nining377/UnblockMusicPro_Xposed)
        - [网易云换源插件](https://github.com/Xposed-Modules-Repo/com.blanke.diaomao163)
        - [HookVip：解锁部分App会员](https://github.com/Xposed-Modules-Repo/Hook.JiuWu.Xp)

        - [知了：知乎去广告](https://github.com/shatyuka/Zhiliao)
        - [微博极速版去广告](https://github.com/Xposed-Modules-Repo/me.zhenxin.thisreallylite)
        - [大圣净化](https://github.com/Xposed-Modules-Repo/com.ext.star.wars)

        - [哔哩发评反诈：检测评论是否被吞](https://github.com/freedom-introvert/biliSendCommAntifraud)
        - [哔哩漫游，解除B站客户端番剧区域限制](https://github.com/yujincheng08/BiliRoaming)

        - [Qianji_auto：自动记账](https://github.com/Auto-Accounting/Qianji_auto)

        - [MIUI 生活质量提升](https://github.com/Xposed-Modules-Repo/io.github.chsbuffer.miuihelper)
        - [miui传送门增强 -- TaplusExtension](https://github.com/Xposed-Modules-Repo/io.github.yangyiyu08.taplusext)
        - [customiuizer](https://github.com/monwf/customiuizer)

        - [Jshook：对应用程序注入rhino/frida，你只需要会js就可以快速实现hook](https://github.com/Xposed-Modules-Repo/me.jsonet.jshook)

## 救砖

### magisk模块变砖

- 进入`/data/adb/modules/`（magisk模块目录），删除导致变砖的magisk模块。

    - 多种方法进入目录删除模块：
        - 1.twrp删除
        - 2.使用小米手机自带的recovery安全模式，使用有root权限的文件管理器

- 提取当前刷机包的boot.img，进入fastboot刷入

## rom

- [crdroid：类原生](https://xdaforums.com/t/crdroid-stable-xiaomi-mi-10.4660391/)

## GSI

- [TrebleInfo：检查是否支持GSI](https://gitlab.com/TrebleInfo/TrebleInfo)

- [ErfanGSIs：制作GSI](https://github.com/erfanoabdi/ErfanGSIs)

- [DSU-Sideloader: 通过DSU安装GSI](https://github.com/VegaBobo/DSU-Sideloader)

## [小刘不是程序员：如何挂载安卓系统镜像？](https://www.bilibili.com/video/BV1gL411D7hE)


# 逆向

## [ida-droid: run ida pro using proot on android](https://github.com/wsdx233/ida-droid)
## [frida：hook逆向](https://frida.re/docs/home/)

- pc上安装frida
    ```sh
    pip install frida-tools
    ```
- 手机上安装frida
    - [下载frida-server](https://github.com/frida/frida/releases)
    ```sh
    adb push frida-server-16.0.18-android-arm64 /data/local/tmp/
    adb shell "chmod 755 /data/local/tmp/frida-server-16.0.18-android-arm64"
    adb shell "/data/local/tmp/frida-server-16.0.18-android-arm64 &"
    ```

- pc上操作
    ```sh
    # 查看手机上的安装应用
    frida-ps -U

    ```


# 类似项目

- [awesome-android-root](https://github.com/fynks/awesome-android-root)

- [foss-apps: a list of 100+ awesome open source android apps 📱](https://github.com/albertomosconi/foss-apps)
