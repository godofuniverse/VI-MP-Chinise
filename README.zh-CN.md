<p align="center">
  <img src="design/screenshots/banner.png" alt="VI:MP 多人游戏" width="820">
</p>

<p align="center">
  <b>面向 GTA VI 的多人游戏项目，玩法理念类似 FiveM 和 alt:V。</b><br>
  <a href="https://github.com/godofuniverse/VI-MP-Chinise/actions">简体中文构建</a> &middot;
  <a href="https://github.com/VI-MP/VI-MP/releases">上游正式版</a> &middot;
  <a href="https://vimp.app">官方网站</a> &middot;
  <a href="https://discord.gg/PAAVfqVw6M">Discord</a>
</p>

这是 VI:MP 的简体中文本地化 Fork，基于上游 [VI-MP/VI-MP](https://github.com/VI-MP/VI-MP) 0.3.9 项目。目标是让中文玩家更容易安装启动器、配置游戏、加入服务器和使用多人游戏功能。

> **重要说明：** VI:MP 仍处于早期实验阶段，可能存在故障。请备份游戏存档。本项目与 Rockstar Games、Take-Two Interactive 无关联，也不包含 GTA VI 游戏文件。你必须自行拥有游戏和可运行游戏的运行环境。

## 下载简体中文版

打开本 Fork 的 [Actions 页面](https://github.com/godofuniverse/VI-MP-Chinise/actions)，分别下载最新成功构建的启动器和客户端：

- **启动器：** `VI-MP-0.3.9-Simplified-Chinese-launcher`，解压后得到 `vimp.exe`。
- **游戏客户端：** [最新成功的客户端构建](https://github.com/godofuniverse/VI-MP-Chinise/actions/runs/52504745172)，Artifact 名称为 `VI-MP-0.3.9-Simplified-Chinese-client`，解压后得到 `vimp.asi`。

注意：这两个 Artifact 目前是分开的自动构建产物。客户端 Artifact 只有 `vimp.asi`，**不是完整安装包**；不要把它当作完整 VI:MP 发行版，也不要在未配套客户端依赖和文件校验清单的情况下手动覆盖现有运行环境中的插件。完整整合包仍在制作中。

Artifact 默认保留 30 天；过期后需要从 Actions 下载新的成功构建。

## 当前汉化范围

- **启动器：** 简体中文语言包已加入语言列表，可在 Settings（设置）→ Language（语言）中选择“简体中文”。
- **语言完整性：** 中文语言文件与英文源文件保持相同的 622 个键；构建前会运行占位符、标签和键名检查。
- **游戏内 F2 设置菜单：** 设置、界面、语音、按键、玩家与世界、战斗、武器、载具、外观、连接和调试选项已加入简体中文。
- **游戏内连接界面：** 连接中、资源下载/加载、进入世界等阶段，以及部分玩家状态和连接通知已加入中文。
- **仍未完全汉化：** 聊天界面细节、控制台、命令行、部分 HUD 文案和服务器自定义资源仍可能显示英文。玩家输入、服务器名称、玩家名称及服务器公告不会被自动翻译。

客户端默认根据 Windows 显示语言选择中文；也可用环境变量 `VIMP_LANGUAGE=zh-CN` 强制简体中文，或设为 `VIMP_LANGUAGE=en` 保持英文。

## 玩家快速开始

1. 准备 Windows 10/11 64 位系统、自己的 GTA VI 1.0.2.1，以及已经能启动游戏的兼容运行环境。上游目前以 larp 为主要测试环境；VODKA、VIctory、Raptor、Darner 等分支的兼容性请以实际测试为准。
2. 下载并解压本项目 Actions 中最新成功的简体中文启动器 Artifact。完整整合包发布前，请不要单独替换客户端插件。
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
