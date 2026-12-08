# Advanced Genie Editor 3 · 简体中文汉化版

> **By RemonBo**
> 基于 **Advanced Genie Editor 3 (AGE3) 2026.12.8** 的简体中文汉化版本。
> 本汉化使用 **DeepSeek-V4.1-Flash-107** 完成。


![AGE3 简体中文界面](screenshots/AGE3-界面总览.png)

---

## 这是什么

**Advanced Genie Editor 3 (AGE3)** 是《帝国时代》系列（AoE1 / AoE2 / AoE2DE / 星战银河战场）的 DAT 数据编辑器，由 **Mikko Tapio Partonen (Tapsa)** 开发并以 **GPLv3** 开源。

本仓库提供的是 AGE3 的**简体中文汉化版**：只替换程序内的英文字符串为中文，**不修改任何程序逻辑、不改文件大小、不改变程序行为**。

| 项目 | 内容 |
| --- | --- |
| 原始程序 | Advanced Genie Editor 3 (AGE3) 2026.12.8 |
| 汉化范围 | 界面菜单、按钮、字段名、下拉项、提示语、错误信息、工具提示 |
| 汉化方式 | 程序内 ASCII 字符串原位替换为 GBK 中文，长度不超过原串 |
| 文件大小 | 8,596,992 字节（与官方原版**逐字节等长**） |
| 程序逻辑 | 未修改（代码段零改动，重定位表零改动） |
| 汉化工具 | DeepSeek-V4.1-Flash-107 |

---

## 下载

完整绿色包在本仓库的 **Releases** 页面：

> <https://github.com/198agk/AdvancedGenieEditor3---Chinese---ByRemonBo/releases>

AdvancedGenieEditor3.exe 的 SHA-256：

~~~
F71C32613F503D9356BD19588F287C323566C5501900C28D317CF0D1E6BA39E0
~~~

---

## 包内文件

| 文件 | 说明 |
| --- | --- |
| AdvancedGenieEditor3.exe | AGE3 汉化主程序 |
| AGE3NamesV0007.ini | 名称表（护甲、地形表、文明资源等），UTF-8 |
| 语言文件/AGE3Lang_zh.txt | 中文文本语言文件（GBK，36,607 条） |
| 语言文件/AGE3Lang_en.txt | 英文原始语言文件（对照用） |
| 语言文件/说明-怎么用.txt | 语言文件使用说明 |
| 汉化说明.txt | 汉化范围、原理、备份与还原 |
| 防伪声明.txt | 免费开源声明 |

---

## 使用

1. 解压整个文件夹（绿色版，无需安装）。
2. 双击 AdvancedGenieEditor3.exe —— 界面即为中文。
3. 想让**单位 / 科技 / 文明列表**也显示中文名，按「语言文件/说明-怎么用.txt」操作一次：
   「打开 文件...」→ 勾选语言文件 → 选中「语言文件/AGE3Lang_zh.txt」→ 选择 dat → 「打开」。

> **重要**：游戏目录里的 key-value-strings-utf8.txt 是 UTF-8 编码，而 AGE3 按系统本地代码页（简体中文 = GBK / CP936）读取。
> **不要直接选游戏自带的那份**，否则一定显示乱码 —— 请使用包内的 AGE3Lang_zh.txt。

---

## 汉化说明

### 翻译范围

- 菜单栏、工具栏、标签页、按钮
- 所有字段名与下拉选项
- 全部工具提示（含多行说明块）
- 错误信息、警告、状态栏文本
- 效果命令、科技命令等格式化字符串（保留 %d / %s / 占位符）

### 未翻译的部分

以下内容**有意保留英文**，因为它们不属于用户界面：

1. **wxWidgets 库内部断言**（约 700 条）
   如 must have a valid window、wxWindow cannot be part of a wxEvtHandler chain。
   这些是程序内部断言，仅在程序自身出错时输出；翻译后会破坏断言处理机制。

2. **第三方库诊断信息**（约 200 条）
   zlib / libpng / miniaudio / WASAPI / WinMM 等库的日志文本。

3. **程序内部标识符与调试输出**
   变量名、源文件路径、std::format 异常文本等。

4. **DAT 数据内容**
   单位名、科技名、文明名等来自 empires2_x2_p1.dat，属于游戏数据而非程序文本。

### 技术细节

- 所有中文字符串以 **GBK (CP936)** 编码原位写入。
- 每条译文长度严格不超过原英文字符串占用空间，右侧以 NUL 补齐。
- 文件大小与原版完全一致（8,596,992 字节）。
- 代码段（.text）零改动；重定位表（.reloc）零改动。

---

## 原版与致谢

### Advanced Genie Editor 3

- **作者**：Mikko Tapio Partonen (**Tapsa**) 及贡献者
- **许可证**：GNU General Public License v3.0 (GPLv3)
- **官方 GitHub**：<https://github.com/Tapsa/AGE>
- **genieutils 库**：<https://github.com/Tapsa/genieutils>
- **官方论坛帖**：<http://aok.heavengames.com/cgi-bin/forums/display.cgi?action=st&fn=9&tn=44059&st=recent&f=9,44059,0,365>

AGE3 原始版权声明（程序内「关于」窗口原文）：

~~~
GPLv3 2011 - 2026

Developers:
Mikko Tapio Partonen (Tapsa), since 2.0b (2011)
~~~

### 第三方组件

AGE3 官方发布包内含以下第三方二进制，版权归各自作者所有，此处按原样分发：

| 组件 | 许可证 |
| --- | --- |
| wxWidgets 3.3.4 | wxWindows Library Licence |
| LZ4 | BSD 2-Clause |
| zlib | zlib License |
| libpng | libpng License |
| miniaudio | Public Domain (Unlicense) |
| genieutils | GPLv3 |

---

## 许可

### 本汉化版

本汉化版作为 AGE3 的衍生作品，同样以 **GNU General Public License v3.0** 发布。许可证全文见仓库根目录的 [LICENSE](LICENSE)。

你可以自由地：

- **使用** —— 用于任何目的
- **研究** —— 查看汉化内容
- **修改** —— 按自己的需要调整
- **分发** —— 复制并分享给他人

但必须遵守 GPLv3 的条款，包括：

- 分发时**保留原始版权声明与本许可证**
- 分发二进制时**提供或承诺提供对应源代码**
- 衍生作品同样以 **GPLv3** 发布

AGE3 的完整源代码由原作者 Tapsa 在 <https://github.com/Tapsa/AGE> 提供。

### 汉化部分

本仓库中的汉化文本、名称表、语言文件整理工作由 **RemonBo** 完成，同样以 GPLv3 发布，转载与二次发布请保留署名 **By RemonBo**。

---

## 免责声明

- 本汉化版**按「现状」提供，不附带任何明示或暗示的担保**，包括但不限于对适销性、特定用途适用性的担保。
- 使用本程序修改游戏数据所导致的任何后果（包括存档损坏、游戏崩溃、多人游戏不同步、账号问题等）由使用者自行承担。
- 本汉化版与 Microsoft、Xbox Game Studios、Forgotten Empires、World's Edge 等公司**无任何关联**。
- 《帝国时代》（Age of Empires）为 Microsoft Corporation 的注册商标。
- 本汉化版**不包含任何游戏资源文件**，仅包含程序文本翻译。

---

## 防伪声明

**本汉化版完全免费、完全开源。**

- 如果你是**花钱买到的，请立即退款** —— 作者没有、也不会出售这个包。
- 唯一发布渠道：
  - GitHub：<https://github.com/198agk>
  - B 站：<https://space.bilibili.com/6978282>
  - 爱发电：<https://afdian.com/a/RemonBo>
- 本包不会要求你付费解锁任何功能，也不会索要游戏账号或密码。

---

## English Summary

A Simplified Chinese localization of **Advanced Genie Editor 3** (AGE3) 2026.12.8, originally developed by Mikko Tapio Partonen (Tapsa) and licensed under **GPLv3**.

- **Localized by**: RemonBo, using **DeepSeek-V4.1-Flash-107**
- **Scope**: UI menus, buttons, field names, dropdown items, tooltips, error messages
- **Method**: In-place ASCII-to-GBK string replacement; file size unchanged (8,596,992 bytes); no program logic modified
- **Not translated**: wxWidgets internal assertions, third-party library diagnostics, internal identifiers, and DAT game data

Original project: <https://github.com/Tapsa/AGE>

This localization is distributed under **GPLv3** as a derivative work of AGE3. See [LICENSE](LICENSE) for the full text.

**Disclaimer**: Provided "as is", without warranty of any kind. Not affiliated with Microsoft, Xbox Game Studios, Forgotten Empires, or World's Edge. Age of Empires is a trademark of Microsoft Corporation.
