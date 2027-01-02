<img src="icon.png" width="96" alt="Veli">

# Android 和 Android TV 上的 Veli

[English](README.md) · [Русский](README.ru.md) · **简体中文** · [العربية](README.ar.md) · [فارسی](README.fa.md)

免费的 VPN 应用，适用于 Android 8.0 及更新版本的手机、平板和电视。粘贴 VPN 服务商给的链接，扫描二维码，或者连接自己的服务器。无需注册，也不要邮箱。

**[下载](https://velivpn.com/dl/android/)** · [网站](https://velivpn.com/zh/download/android/) · [文档](https://velivpn.com/zh/docs/android/)

<p>
<img src="images/zh/home.webp" width="32%" alt="主页，VPN 已开启">
<img src="images/zh/profiles.webp" width="32%" alt="配置">
<img src="images/zh/apps-and-sites.webp" width="32%" alt="应用与网站">
</p>

- [选哪个文件](#选哪个文件)
- [装到手机上](#装到手机上)
- [装到电视上](#装到电视上)
- [能连哪些](#能连哪些)
- [应用能做什么](#应用能做什么)
- [自己的服务器](#自己的服务器)
- [连不上时](#连不上时)

## 选哪个文件

| 文件 | 适合什么 | |
|---|---|---|
| 通用文件 | 任何手机、平板或电视。不确定就选这个 | [下载](https://velivpn.com/dl/android/) |
| arm64-v8a | 几乎所有手机，文件更小 | [下载](https://velivpn.com/dl/android-arm64/) |
| armeabi-v7a | 大多数电视、电视盒子和旧手机，文件更小 | [下载](https://velivpn.com/dl/android-armv7/) |
| x86_64 | 模拟器和 x86 设备 | [下载](https://velivpn.com/dl/android-x86_64/) |

下载了大的那个也没关系：之后应用会自动用适合你处理器的文件更新。

## 装到手机上

1. 下载 APK 并打开。手机会询问是否允许安装来自此来源的应用，请允许。
2. 打开 Veli。还没有服务器时，「添加」就在「首页」上。粘贴链接、密钥或订阅地址，也可以扫描二维码或打开文件。
3. 点大按钮。第一次连接时，Android 会请求 VPN 权限。按钮变绿，下方出现速度。
4. 为了不让系统在后台停掉 VPN：「设置」→「后台运行」→ Veli →「不优化」。

服务器已经在电脑上的 Veli 里了？在电脑上打开该配置的菜单，选择「手机二维码」，再用手机扫描：「添加」→「扫描二维码」。

## 装到电视上

<p>
<img src="images/zh/tv.webp" width="70%" alt="电视上的 Veli">
</p>

1. 在电视上装 Downloader 应用，在里面输入 `velivpn.com/dl/tv`。也可以用 U 盘把 APK 拷过去。电视询问时，允许安装。
2. 打开 Veli，选择「用手机添加」。屏幕上会出现二维码。
3. 用手机摄像头对准二维码。手机要和电视在同一个家庭网络里。在打开的页面上粘贴链接并发送，服务器就会出现在电视上。
4. 在大按钮上按确认键，并允许 VPN。

这个页面由电视自己提供，只在你的家庭网络内、二维码还在屏幕上时有效。想让电视重启后 VPN 自动恢复，请打开「设置」→「开机自动连接」。

遥控器只用方向键、确认键和返回键。在配置上长按确认键，会打开它的菜单。

三星和 LG 电视用的不是 Android，装不了 Veli。可以把它装在[路由器](https://github.com/velivpn/veli-routers)上，或者接一个 Android TV 盒子。

更多：[Android TV](https://velivpn.com/zh/docs/tv/)

## 能连哪些

| | |
|---|---|
| 手机上可用 | VLESS 和 Reality、VMess、Trojan、Shadowsocks、Hysteria2、WireGuard、AmneziaWG、Veli |
| 只能在电脑上用 | OpenVPN、TUIC、sing-box 的现成配置 |
| 订阅 | 普通订阅和 Clash 订阅，应用会读取列表中的服务器 |

如果某个链接在手机上用不了，应用会马上告诉你。

## 应用能做什么

- **真正检查服务器。** 服务器能 ping 通，VPN 却可能过不去。Veli 检查协议本身，并显示用时或原因：「被阻断」「无响应」「端口关闭」。
- **最快。** 只从真正能通过流量的服务器里选。
- **应用与网站。** 哪个应用走 VPN，哪个绕开。有现成的网站列表，也可以让整个国家直连。
- **快捷开关和小组件。** 无需打开应用，就能开启 VPN、切换到下一个服务器或暂停 15 分钟。
- **暂停和时间表。** 暂停结束后 VPN 自己恢复，也可以按星期和时间开关。两项都在「设置」里。
- **诊断。** 一个按钮检查网络、网站、隐私和速度。
- **电脑上的备份。** 「设置」→「备份」可以打开 Veli 在电脑上制作的文件：配置、订阅和文件夹都会导入。
- **更新。** 有新版本时，「首页」上会出现提示。点「更新」即可覆盖安装，配置和设置都会保留。

## 自己的服务器

用手机就能让 Veli 在你的服务器上装好 VPN：「添加」→「自己的服务器」，然后填入主机商给的地址和密码。服务器需要什么、之后还能做什么，见[自己的服务器](https://velivpn.com/zh/docs/server/)。

## 连不上时

| 看到什么 | 怎么办 |
|---|---|
| VPN 自己关掉 | 「设置」→「后台运行」→ Veli →「不优化」 |
| 显示已连接，但没有网络 | 换一台服务器试试。检查 Android 网络设置里的私人 DNS 是否为关闭或自动 |
| 服务器显示「被阻断」 | 当前网络不放行这种协议。换一台用其他协议的服务器 |
| 扫了电视上的二维码，手机打不开页面 | 手机和电视要在同一个家庭网络里，不能用访客网络，也不能用移动数据。二维码五分钟内有效，过期后点「显示新的二维码」 |
| 电视上没有弹出 VPN 授权请求 | 有些电视的系统不含 VPN 功能。这样的电视用不了 VPN 应用 |
| 时间表执行得晚 | 关闭 Veli 的电池优化 |

更多：[Android](https://velivpn.com/zh/docs/android/)、[连不上时](https://velivpn.com/zh/docs/troubleshoot/)

## 校验文件

每个文件的 SHA-256 都在[下载页面](https://velivpn.com/zh/download/)底部。请只从 [velivpn.com](https://velivpn.com/zh/download/) 下载 Veli。

## 提问和报告问题

请在 [velivpn/veli 里新建一个 issue](https://github.com/velivpn/veli/issues)：所有应用的问题都在那里。写明手机或电视的型号、Android 版本和 Veli 版本。请不要公开你的链接和密钥。

代码目前是私有的。这个仓库用来放下载链接和文档。

[条款](https://velivpn.com/zh/terms/) · [隐私](https://velivpn.com/zh/privacy/)
