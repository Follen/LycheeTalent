<div align="center">

<img src="docs/media/logo.png" width="88" alt="荔枝标识">

# 荔枝天赋

**找到这一战的天赋，把精力留给战斗。**

打开天赋页，选副本，双击应用。

[简体中文](README.md) · [English](README.en.md)

[![版本](https://img.shields.io/badge/version-1.1.5-d53c49?style=flat-square)](Changelog.md)
[![WoW](https://img.shields.io/badge/WoW-Retail%2012.1.7-6d587c?style=flat-square)](#install)
[![Lua](https://img.shields.io/badge/Lua-5.1-2c2d72?style=flat-square&logo=lua&logoColor=white)](addon/LycheeTalent)
[![语言](https://img.shields.io/badge/语言-中文%20%2F%20English-526b5d?style=flat-square)](#faq)

[![职业](https://img.shields.io/badge/职业-13-b79857?style=flat-square)](#data)
[![专精](https://img.shields.io/badge/专精-40-536b85?style=flat-square)](#data)
[![许可](https://img.shields.io/badge/license-非商业%20·%20署名-d53c49?style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Follen/LycheeTalent?style=flat-square&color=b79857)](https://github.com/Follen/LycheeTalent/stargazers)
[![Issues](https://img.shields.io/github/issues/Follen/LycheeTalent?style=flat-square&color=687581)](https://github.com/Follen/LycheeTalent/issues)

[安装](#install) · [怎么用](#use) · [游戏截图](docs/media/README.md) · [更新记录](Changelog.md) · [性能](PERFORMANCE.md)

<img src="docs/media/talents-overview.png" width="1080" alt="实机截图：原生天赋树旁的荔枝天赋大秘境推荐列表">

<sub>原生天赋页旁边，就是这一场需要的方案。</sub>

</div>

换副本时，不必再翻网页找字符串，也不用在一长串方案里辨认名字。荔枝天赋参考 **WCL 高表现记录**，按副本和首领整理推荐；你自己的方案，也能一起保存、关联和切换。

<a id="use"></a>

## 打什么本，就选什么天赋

| 想做什么 | 在哪里操作 |
| :--- | :--- |
| 选一套大米天赋 | 打开「大秘境」，在顶部选英雄天赋系，找到副本并双击方案 |
| 为下一个首领做准备 | 打开「团本」，选英雄天赋系与英雄／史诗难度，再找首领 |
| 看推荐从哪里来 | 悬停看记录信息；点行末 `…` 查看 WCL 来源 |
| 收下朋友分享的天赋 | 「我的方案」→「导入方案」，粘贴字符串 |
| 留住当前这套天赋 | 「我的方案」→「保存当前」 |
| 改名、换图标或关联副本 | 在个人方案的 `…` 菜单中选择编辑 |
| 分享给队友 | 在 `…` 菜单中复制字符串，然后按 Ctrl+C |

导入和保存只加入你的方案库，**双击应用才会切换天赋**。每个专精共用一个名为「荔枝天赋」的原生方案，不会为每个副本新增一栏。

顶部英雄天赋选择只切换推荐列表，按专精记忆，大秘境和团本沿用同一选择；不会自动改变游戏天赋。“我的方案”不受筛选影响。应用进度和需要处理的问题显示在界面内，普通切换不刷聊天框。

### 动作条，也跟着方案走

某套天赋需要不同的技能摆放？在这套方案的 `…` 菜单中勾选「独立动作条」，下次应用时使用它自己的布局。取消后，下次应用使用该专精的共用布局。当前布局的手动调整会在下次切换前保存，共用和独立布局分别记录。它管理动作条内容，不修改按键绑定。

动作条复用游戏里已有的宏，不额外预留宏位，也不在切换时改写宏正文。多套布局使用同一个宏时，共同使用它最新的内容；宏原文备份继续保留。引用的宏已被删除时，保留对应格子和内部恢复记录；天赋确认切换后统一显示“已应用”。

本次保存结构升级不迁移旧 SV。首次加载后，个人方案、偏好和动作条记录从空数据重新建立；游戏内原生宏和原生天赋方案保留。

### 到地方了，提醒你换

进入副本，或在可识别的团本首领附近停下时，荔枝会显示对应推荐。个人方案也可以关联多个副本或首领。**点击「切换」才应用**；战斗中收起提醒，当前已使用对应方案时不再提示。

不需要提醒时，点右上角齿轮关闭「天赋切换提醒」。它同时控制内置推荐和个人方案。

<img src="docs/media/encounter-reminder.png" width="640" alt="实机截图：到场后显示副本名称、推荐天赋和切换按钮">

<table>
<tr>
<td width="50%"><img src="docs/media/raid-builds.png" alt="团本：按英雄或史诗难度选首领天赋"></td>
<td width="50%"><img src="docs/media/personal-builds.png" alt="我的方案：导入、保存与关联场景"></td>
</tr>
<tr><td align="center">下一个首领，用对应天赋</td><td align="center">自己的方案，也随时在手边</td></tr>
</table>

[查看全部实机截图](docs/media/README.md)

<a id="install"></a>

## 安装，打开就能用

1. 下载[源码 ZIP](https://github.com/Follen/LycheeTalent/archive/refs/heads/main.zip)，或在[发布页](https://github.com/Follen/LycheeTalent/releases)选择可用的安装包。
2. 源码 ZIP：把 `addon` 内的 **`LycheeTalent` 和全部 `LycheeTalent_Data_*` 文件夹**复制到正式服 `_retail_/Interface/AddOns/`。安装包则直接解压这些文件夹。
3. 进入游戏，在插件列表启用荔枝天赋及职业数据包，打开原生天赋页。也可以输入 **`/lt`** 或 **`/lycheetalent`**。

正确目录是 `Interface/AddOns/LycheeTalent/LycheeTalent.toc`，不要多套一层仓库文件夹。第一次安装后若游戏没有发现插件，回到角色选择界面检查插件列表。

这是独立插件，无需安装荔枝启动器、WCL 客户端或配置 API 密钥。13 个职业数据包按需加载，完整安装不会在登录时读入全职业数据。

<a id="data"></a>

## 推荐从哪里来

当前随包数据采集于 **2026-12-06（UTC）**，覆盖 13 职业、40 专精、8 个大秘境场景及团本首领，按英雄天赋系分别保存推荐；团本区分英雄和史诗难度。奶骑改从全榜选择，毒牙祭坛的两系推荐都要求原日志带“无拘自由”（双自由）。采集时间、数量与范围见 [数据发布记录](data/publication.json)。

大秘境按副本、专精和英雄系选择有完整原始天赋的最高限时记录，同层取更短用时。本批先按最近 14 天窗口全量采集（每组合最多 3 页），再对缺失英雄系在当前赛季／团本分区全期内补查至第 6 页并通过 12.1.7 DB2 节点校验；仍无完整记录的组合留空。推荐是实战参考，适合你的选择仍与装备、队伍和打法有关。

数据随插件版本更新，游戏内不联网采集。更新赛季后应使用对应数据版本。

<a id="faq"></a>

## 常见问题

**支持哪些客户端？** 当前面向正式服 12.1.7（TOC 120107）；不是怀旧服插件。界面提供中文和英文。

**会覆盖我已有的原生方案吗？** 插件复用自己的原生方案。原生栏位不足时会停止，需你在原生界面腾出栏位；不会自动删除其他方案。

**为什么有时不提醒？** 当前天赋已匹配、正在战斗、关闭提醒或没有可靠的场景信息时不会提示。普通／随机团本不会套用英雄推荐；地图位置受限时不会猜测首领。

**性能怎么样？** 职业数据按需加载，列表与图标控件复用。已测结果和待覆盖场景见 [PERFORMANCE.md](PERFORMANCE.md)。

**如何反馈？** 到 [Issues](https://github.com/Follen/LycheeTalent/issues) 留下客户端版本、专精、操作步骤与错误信息。截图前请遮去个人聊天信息。

## 协议与项目资料

使用与荔枝相同的 **Lychee 非商业署名许可证 1.0**，项目名称及来源指向荔枝天赋；完整条款见 [LICENSE](LICENSE)，第三方与游戏素材见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

[开发说明](docs/development.md) · [天赋与动作条机制](docs/talent-application.md) · [平台介绍与素材](docs/publishing/README.md)
