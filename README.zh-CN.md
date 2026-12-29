<p align="center">
  <img src="design/screenshots/banner.png" alt="VI:MP 多人游戏" width="820">
</p>

<p align="center">
  <b>面向 GTA VI 的多人游戏项目，玩法理念类似 FiveM 和 alt:V。</b><br>
  <a href="https://github.com/godofuniverse/VI-MP-Chinise/actions">简体中文构建</a> &middot;
  <a href="https://github.com/godofuniverse/VI-MP/releases">上游正式版</a> &middot;
  <a href="https://vimp.app">官方网站</a> &middot;
  <a href="https://discord.gg/PAAVfqVw6M">Discord</a>
</p>

这是 VI:MP 的简体中文本地化 Fork，基于上游 [VI-MP/VI-MP](https://github.com/VI-MP/VI-MP) 0.3.9 项目。目标是让中文玩家更容易安装启动器、配置游戏、加入服务器和使用多人游戏功能。

> **重要说明：** VI:MP 仍处于早期实验阶段，可能存在故障。请备份游戏存档。本项目与 Rockstar Games、Take-Two Interactive 无关联，也不包含 GTA VI 游戏文件。你必须自行拥有游戏和可运行游戏的运行环境。

## 下载简体中文版

打开本 Fork 的 [Actions 页面](https://github.com/godofuniverse/VI-MP-Chinise/actions)，选择最新一次成功的 **Simplified Chinese launcher** 工作流，在 Artifacts 区域下载：

`VI-MP-0.3.9-Simplified-Chinese-launcher`

解压后得到 `vimp.exe`。这是启动器程序，不是完整游戏，也不是完整安装包。首次使用仍需要准备兼容的 GTA VI 游戏目录和运行环境。

Artifact 是 CI 临时构建产物，默认保留 30 天。后续如发布正式 Release，请以 Releases 页面为准。

## 当前汉化范围

- **启动器：** 简体中文语言包已加入语言列表，可在 Settings（设置）→ Language（语言）中选择“简体中文”。
- **语言完整性：** 中文语言文件与英文源文件保持相同的 622 个键；构建前会运行占位符、标签和键名检查。
- **游戏内暂停菜单：** 客户端已有简体中文/繁体中文的断开连接与退出确认文字。
- **尚未完整汉化：** 游戏内 F2 设置菜单、聊天、通知、控制台、命令行和部分客户端提示仍可能显示英文。服务器名称、玩家输入内容、脚本资源内容也不由启动器语言包翻译。

## 玩家快速开始

1. 准备 Windows 10/11 64 位系统、自己的 GTA VI 1.0.2.1，以及已经能启动游戏的兼容运行环境。上游目前以 larp 为主要测试环境；VODKA、VIctory、Raptor、Darner 等分支的兼容性请以实际测试为准。
2. 下载并解压本项目 Actions 中最新成功的简体中文启动器 Artifact。
3. 运行 `vimp.exe`，首次启动按快速设置选择运行环境目录、游戏程序和玩家名称。
4. 在服务器列表选择服务器，或输入服务器 IP:端口进行直连，然后点击 Connect（连接）。
5. 进入游戏后常用按键：

| 按键 | 功能 |
|---|---|
| Enter | 打开文字聊天 |
| N（按住） | 按键说话（也可在 F2 设置开放麦克风） |
| G | 作为乘客上车 |
| F2 | VI:MP 游戏内菜单 |
| F3 | 显示/隐藏玩家列表 |
| F8 | 控制台 |

更完整的安装、连接、按键、更新和故障诊断说明见[简体中文玩家指南](docs/PLAYING.zh-CN.md)。

## 项目与上游

- 本地化 Fork：[`godofuniverse/VI-MP-Chinise`](https://github.com/godofuniverse/VI-MP-Chinise)
- 上游项目：[`VI-MP/VI-MP`](https://github.com/VI-MP/VI-MP)
- 上游版本基线：0.3.9
- 许可证：GPL-3.0（具体版权和第三方声明以仓库 LICENSE、THIRD_PARTY.md 为准）

本 Fork 的汉化修改尽量与上游代码分离，避免改变多人同步、网络协议和游戏逻辑。遇到问题时，请提供启动器版本、运行环境类型和诊断日志；不要公开分享密码、令牌或其他隐私信息。
