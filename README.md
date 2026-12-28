<div align="center">

# Hi 👋 我是 杨田

**YTJS1206** · 学生 · 主要折腾 Minecraft 服务端和插件

[![GitHub](https://img.shields.io/badge/GitHub-YTJS1206-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YTJS1206)
[![Email](https://img.shields.io/badge/Email-310017847%40qq.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:310017847@qq.com)

</div>

---

### 关于我

我是学生，平时主要写 Java，做 Minecraft 服务端相关的东西：维护 Folia 的分支 YT-Folia，也会写服务端插件（YTtab 等）；最近在用 C# / WPF 写一个 Minecraft 启动器，也在给 DeepSeek Harness 桌面端写插件。

做东西的习惯是先在自己的服务端上真跑一遍再发出来，所以 YT-Folia 和 YTtab 的每个版本都实际启动验证过，Release 里直接附能用的 jar。

A student working on Minecraft server software in Java. I maintain YTFolia, a fork of PaperMC/Folia, write server plugins such as YTtab, and build desktop plugins for DeepSeek Harness. Everything is started and tested on a real server before it is published.

---

### 项目

**YT-Folia**：PaperMC/Folia 的分支，把开服实际要用的东西补齐。

- 服务端 GUI 修复：Players 面板、Avg tick(MSPT)、TPS 显示真实数据
- 区域 MSPT：/regionmspt 动作栏 + 区域边界粒子 + YTFoliaTab 占位符接口
- 生电机器：刷地毯机、破基岩机、无头活塞，可开关
- 区域线程安全的 /save-all 与 /save-all flush
- 恢复 23 条被上游禁用的原版指令，控制台执行自动排到区域线程
- 精确出生点、/tick freeze、计分板跨区域解锁、世界卸载修复
- 26.3 版另有 /plugins reload：不重启服务端重载所有插件

1.21.11 与 26.3 两个版本，各有中文版和英文版，图标用 Folia 官方图标。

仓库：https://github.com/YTJS1206/YT-Folia

发布：https://github.com/YTJS1206/YT-Folia/releases

**YTtab**：Minecraft Tab 列表插件，一个 jar 同时提供性能/区域占位符和自带的 Tab 显示。

- 性能占位符：TPS、MSPT、Ping、内存、在线人数、运行时长、日期时间、世界名、欢迎语
- 区域占位符：玩家所在区域的 MSPT、TPS、负载、区域编号（走 YTFoliaTab 接口）
- 动画占位符：%yttab_animation:动画名%，按配置里的帧序列循环播放，支持 RGB 颜色
- 自带显示：Tab 页头页脚、玩家列表名格式、侧边计分板、Boss 血条
- 与 TAB 插件共存：检测到 TAB 时只注册占位符，/tab reload 后自动补注册
- 支持 Paper / Folia / Leaves，1.21.1 到 26.3 单 jar，有中文版和英文版两个分支

仓库：https://github.com/YTJS1206/YTtab

发布：https://github.com/YTJS1206/YTtab/releases

**YTPanel**：开源的 Minecraft 服务器管理面板，以服务端插件/模组形式运行，支持 Paper、Leaves、Folia、Fabric、Forge、NeoForge 和 Pumpkin。

- 网页端管理：仪表盘、玩家、存档、游戏规则、插件、地图、终端、日志和定时任务
- 多服务器：在一个主面板中添加、导入和切换多个 YTPanel 服务端
- 支持 MCP 接入，让 AI 助手可以直接管理服务器

仓库：https://github.com/YTJS1206/YTPanel

**YT-Launcher**：Minecraft 启动器，.NET 10 / WPF。代码主要由 AI 编程助手生成，由我审核、编译并实测。

仓库：https://github.com/YTJS1206/YT-Launcher

**Deepy 插件**：给 DeepSeek Harness（DSH）桌面端写的插件，装在插件管理里直接用。

- 余额显示：在输入框工具栏显示 DeepSeek 账户余额，点一下刷新
- 彻底删除会话：会话右键菜单加「彻底删除会话」，日志送进 Windows 回收站，那一行立即从列表移除
- 界面语言切到中文或英文时会自动跟着变

仓库：

- https://github.com/YTJS1206/deepy-balance
- https://github.com/YTJS1206/deepy-session-purger

---

### 使用的操作系统

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) ![Windows 10](https://img.shields.io/badge/Windows_10-0078D6?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTAgMy40NDlMOS43NSAyLjF2OS40NTFIMG0xMC45NDktOS42MDJMMjQgMHYxMS40SDEwLjk0OU0wIDEyLjZoOS43NXY5LjQ1MUwwIDIwLjY5OU0xMC45NDkgMTIuNkgyNFYyNGwtMTIuOS0xLjgwMSIvPjwvc3ZnPg%3D%3D&logoColor=white) ![Windows 11](https://img.shields.io/badge/Windows_11-0067C0?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![HarmonyOS](https://img.shields.io/badge/HarmonyOS-000000?style=for-the-badge&logo=harmonyos&logoColor=white)

### 编程语言与技术栈

**在用**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)

Java：服务端和插件（YT-Folia、YTtab 等）。

C#：YT-Launcher（.NET 10 / WPF）。

JavaScript：Deepy 插件（DeepSeek Harness 桌面端）。

**在学 / 待学**

![Python](https://img.shields.io/badge/Python-6E7681?style=for-the-badge&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-6E7681?style=for-the-badge&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-6E7681?style=for-the-badge&logo=cplusplus&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-6E7681?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-6E7681?style=for-the-badge&logo=css&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-6E7681?style=for-the-badge&logo=mysql&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-6E7681?style=for-the-badge&logo=kotlin&logoColor=white)

---

### 📊 GitHub

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=YTJS1206&show_icons=true&theme=tokyonight&hide_border=true&locale=cn" />
<img height="160" src="https://streak-stats.demolab.com?user=YTJS1206&theme=tokyonight&hide_border=true&locale=zh_Hans" />

</div>

---

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=YTJS1206&label=访问量&color=0e75b6&style=flat)

<i>感谢来访，欢迎 Star ⭐ 我的项目</i>

</div>
