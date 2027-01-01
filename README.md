<div align="center">
<img src="icon.png" alt="华语电台在线聆听" height="120" width="120">

<h1>华语电台在线聆听</h1>

  <p>🔗 我的其他工具：<a href="https://kele551-apps.pages.dev/">工具合集</a> · <a href="https://github.com/kele551">作者主页</a></p>

<a href="https://github.com/kele551/huayu-radio/releases" title="点击去下载（GitHub 发行版 · 实时）"><img alt="Downloads" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkele551-badge.kele551.workers.dev%2F%3Frepo%3Dhuayu-radio%26kind%3Ddownloads&style=flat-square" height="30"></a>
<a href="https://github.com/kele551/huayu-radio" title="浏览量 · GitHub 访问计数 · 实时"><img alt="浏览量" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkele551-badge.kele551.workers.dev%2F%3Frepo%3Dhuayu-radio%26kind%3Dviews&style=flat-square" height="30"></a>

<img alt="Platform" src="https://img.shields.io/badge/platform-Windows-blue?style=flat-square">
<a href="https://github.com/kele551/huayu-radio/releases"><img alt="Release" src="https://img.shields.io/github/v/release/kele551/huayu-radio?style=flat-square&label=release&color=blue"></a>
<img alt="Last Commit" src="https://img.shields.io/github/last-commit/kele551/huayu-radio?style=flat-square&label=last%20commit&color=blue">

海风（kele551）  https://github.com/kele551
</div>

屏幕顶部常驻一条**胶囊**（灵动岛的形态）：显示正在收听哪个台，点一下向下展开全量华语电台目录，
点台名就开听；任务栏右下角的**托盘（通知区域）**里常驻一枚锈橙齿轮图标，右键就有「打开 / 停止 / 更新 / 清单 / 退出」。
**内置播放内核**（纯 Rust 解码 + 系统音频输出），不依赖 mpv / VLC / ffplay，也不内嵌网页播放器；不做开机自启。

- 电台来源：radios.tw（站内目录，如 中廣流行網 i like Radio 103.3 FM）+ radio-browser.info（开源众包电台库，按地区取台）
- 电台清单可在线热更：改了 `stations.json` 就自动到所有装了的机器上
- 界面字体用**微軟正黑體**（繁体字形），标题走粗体；找不到就退雅黑 / 黑体 / 等线
- 程序图标：锈橙齿轮（`tools/make_icon.py` 生成），exe 与托盘同一个

### 单文件便携（放哪个盘都能跑）

发布的 `huayu-radio.exe` **就是完整程序**：

- 全量电台清单**编译进 exe 里**，旁边不需要 `stations.json`，拷到 U 盘、D 盘、下载目录、桌面，双击即列全量电台；
- 数据（列表缓存、上次收听台、上报队列）优先写 exe 同目录（绿色：连同数据一起带走）；若该目录不可写（Program Files、只读共享、光盘），自动退到 `%LOCALAPPDATA%\twradio`，全程不报错、不影响收听；
- 播放是**进程内**完成的：解码与音频输出都在本程序里，不需要在旁边放 ffplay / mpv，也不走 PATH 找外部播放器；
- 首次运行会悄悄在后台拉一次线上清单落盘，下次启动生效；想立刻刷新就点「清单」按钮或 `--update-list`；
- 唯一和"单文件"冲突的操作是**自更新**：换掉自己要求 exe 所在目录可写，放在只读盘时 `--update` 会提示无法覆盖——这是物理限制，不是程序毛病。
- 进程口径：任务管理器里名字是 **huayu-radio.exe**（「详细信息」页），显示描述为「华语电台在线聆听」；
  播放线程与音频输出都在本进程内，**本程序一结束（含任务管理器强制结束）声音立刻停**，不会留个看不见的进程在后台出声。

## 用法

```
huayu-radio                         打开胶囊界面（点开展开目录，点台名开听）
huayu-radio --tui                            用终端界面挑台（老界面，留着备用）
huayu-radio --station 3                      直接听第 3 个台
huayu-radio --station 中廣流行網               同上，按名字（也认 103.3 这类频率）
huayu-radio --list                           只在控制台列出全部电台
huayu-radio --url <串流地址>                  听任意串流地址
huayu-radio --volume <0-100>                 起播音量（默认 80）
huayu-radio --update                         热更：有新版本就换掉自己并重启
huayu-radio --check-update                   只查有没有新版本，不升
huayu-radio --update-list                    只更新电台清单（在线热更目录）
huayu-radio --update-url <清单地址>            临时换更新源
huayu-radio --report-status                  看错误上报开着没有、有没有积压
huayu-radio --report-test                    发一条测试记录，验证上报链路
huayu-radio --help / --version               帮助 / 版本
```

### 胶囊界面怎么用

- **收起**：屏幕顶部中间一条胶囊，左边是状态灯（绿=播放中 / 灰=待机 / 红=已中断），
  中间是台名 + 频率，右边一个折线箭头。
- **展开**：点胶囊任意位置（或点托盘「打开电台面板」）。上：搜索框（台名 / 频率 / 类型）；
  中：电台列表（点一下就收听；**右键收藏**，收藏后行尾有个红点）；下：音量滑杆 +
  「收听/停止 · 收藏 · 热更 · 清单 · 退出」五个按钮。
- **收起来**：再点一下顶部胶囊。
- **挪位置**：按住胶囊拖到别处（默认贴屏幕顶部中间、置顶）。
- **退出**：托盘图标右键「退出」/ 界面底部「退出」按钮 / 直接关窗口
  （关窗口就退，播放器子进程一并收掉；万一窗口没关掉，1.2 秒后会兜底硬退）。

### 托盘常驻图标（通知区域）

常驻图标只放**系统托盘**（任务栏右下角通知区域），和别的软件排在一起：

```
左键点图标     打开电台面板
右键点图标     弹出菜单
               ├ 打开电台面板
               ├ 停止收听
               ├ 检查更新（热更）
               ├ 更新电台清单
               └ 退出
```

实现要点：程序自己调 `Shell_NotifyIconW` 注册（不依赖第三方库），并做两件加固：

1. **重试**：开机后外壳还没起来时第一次注册会失败，程序会连试 8 次（约 3 秒）；
2. **常显**：注册成功后把 `HKCU\Control Panel\NotifyIconSettings` 里本程序的条目写成
   `IsPromoted=1` 再重新注册一次，这样 Win11 不会把它塞进「^」隐藏区里。

为什么偶尔挂不上：`Shell_NotifyIcon` 受 UIPI 限制，**低权限（受限完整性）进程**去注册会被
直接拒绝（错误码 5）。所以请**正常双击运行**；被别的程序/自动化低权限拉起时，托盘会挂不上，
此时界面底部状态行会写明原因，退出用界面底部的「退出」按钮或直接关窗口。
## 在线升级（热更）

口径：**能热更、能在线升级、不强制签名**。

- 只比较版本号（x.y.z），清单里给了 `sha256` 就顺带做一次完整性校验；
- **不校验 Authenticode 证书、不要求代码签名**；
- 替换方式：运行中的 exe 不能覆盖但可以改名 → 旧版改名为 `huayu-radio.old-<pid>.exe`，
  新版落到原位置 → 直接拉起新版退出旧版；旧文件在下次启动时清掉；
- 下载失败、校验不符、新版拉不起来，都会自动回滚到旧版本，不会把程序留在半截状态。

### 更新清单格式

```json
{
  "version": "0.4.2",
  "url": "https://example.com/huayu-radio.exe",
  "sha256": "可选，小写十六进制",
  "notes": "可选，更新说明"
}
```

### 更新源配置

exe 同目录放 `twradio.ini`（示例见 `twradio.ini.example`）：

```ini
update_url = https://raw.githubusercontent.com/kele551/huayu-radio/main/update.json
auto_update = 1
```

默认源：`https://raw.githubusercontent.com/kele551/huayu-radio/main/update.json`
命令行 `--update-url` 优先级高于 ini。程序会自动套用系统代理（HKCU Internet Settings，
也认 HTTPS_PROXY / ALL_PROXY / HTTP_PROXY 环境变量）。

## 电台清单怎么更新

`stations.json` 就是全部电台（程序启动时优先读本地缓存，没有就拉线上，再不行用内置兜底）。
改完清单直接推仓库，所有装了的机器点「清单」或下次启动就换上新目录。

重新抓一遍再合并：

```powershell
python tools\radios_scrape.py     # 抓 radios.tw 全站（41 个有直连流）
python tools\build_stations.py    # 合并 radio-browser 的华语电台，去重写 stations.json（带 clickcount 热度）
python tools\check_streams.py     # 逐台探活，剔掉打不开的死链，按热度精选排序
python tools\make_icon.py         # 重画图标（icon.png / icon.ico）
```

## 错误上报（默认开启，可一键关闭）

跟自家其它程序（桌面壁纸 / LIVE直播源 等）**同一张共享错误库**，口径一致：

- **只发白名单字段**，发之前先脱敏：URL / 本地路径 / IP / 邮箱 / token 一律换成 `[URL]`/`[PATH]`/`[IP]`/`[EMAIL]`/`[TOKEN]`；
- 上报内容：项目名、事件名、错误类型、脱敏后的错误尾段、版本号、指纹（同一根因归一）、
  会话 id、系统（Windows / x86_64）、**主机名**、日期、最近 20 个动作码；
- **端点只带 publishable key**（配合行级权限只写不可读），PAT / service_role 绝不进客户端；
- 发送失败不丢：进本地 `上报队列-twradio.jsonl`，下次启动补发（上限 50 条）；同指纹 60 秒只发一条；
- 会话心跳：每次运行发「启动」「退出:正常」；上次没正常收尾（崩溃/被强杀）→ 下次启动补一条 `kind=crash`；
- 状态落盘 `上报状态-twradio.json`（最近是否发送成功、待补发条数、版本、主机名、日期）。
- 界面里挂的点：起播 / 停止 / 收藏 / 清单更新（动作码）、播放器启动失败、播放器非 0 退出、
  客户端更新失败、清单拉取失败、界面启动失败。

自检命令：

```
huayu-radio --report-status     看开着没有、有没有积压
huayu-radio --report-test       真发一条测试记录，返回“上报链路正常”
```

关掉：`twradio.ini` 里写 `error_report = 0`（关掉后一条都不发，本地也不排队）。

## 构建

需要 Rust（本机用 1.101.0 windows-gnu）+ w64devkit 的 gcc / windres：

```powershell
.\build.ps1
```

产物：`dist\huayu-radio.exe`（约 10 MB，静态链接，内置解码内核，不需要使用者装任何运行时；exe 里带图标与版本信息）。

## 现状与已知边界

- 已实测：胶囊收起/展开布局、字体渲染、退出链路（菜单「退出」→ 关窗 → 1.2 秒兜底硬退 → 进程消失）、
  「收听/停止/收藏/热更/清单/退出」按钮；托盘注册的失败路径（低权限 → 错误码 5）也实测过。
- 托盘只在**正常双击**（普通权限）下能挂上；被低权限宿主拉起时 `Shell_NotifyIcon` 会拒绝，
  这时界面状态行会写明原因，退出走界面里的「退出」按钮或关窗口。
- 电台清单已探活：逐台实测可播，按热度精选排序
  （radios.tw 站内目录与中廣 / ICRT / 飛碟 / 城市 / 亞洲 / 全國 等大牌在前，其余按 radio-browser 点击数）。
- 已知边界：radios.tw 上 Kiss / HitFM / A-Line 等台只给官方网页播放器、没有直连流，
  目录里没有这几家；需要的话得逐家去各台官网抓官方串流。




