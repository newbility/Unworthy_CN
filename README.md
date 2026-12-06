# 《Unworthy》简体中文补丁 v33-preview

Windows Steam（AppID 613190 / BuildID 2909009）。v33 更新安装器，游戏汉化内容与 v32 相同。其他发行平台及更新版本未实机验证。

### 下载与使用

[v33-preview 预发行](https://github.com/newbility/Unworthy_CN/releases/tag/v33-preview)：[下载 ZIP](https://github.com/newbility/Unworthy_CN/releases/download/v33-preview/Unworthy-CN-v33-preview.zip) · [SHA-256 校验文件](https://github.com/newbility/Unworthy_CN/releases/download/v33-preview/Unworthy-CN-v33-preview.zip.sha256)。可用 `Get-FileHash .\Unworthy-CN-v33-preview.zip -Algorithm SHA256` 比对。关闭游戏并确认 Steam 未在更新或验证后，解压运行 `Unworthy-CN.exe`，浏览或粘贴含 `Unworthy.exe` 与 `data.win` 的目录。先检查状态，再安装；已识别的旧补丁可直接升级，无需先卸载。点击「导出兼容报告」可保存检测结果。

| 状态 | 处理 |
| --- | --- |
| 已知原版或已验证的旧补丁 | 正常安装或升级 |
| 平台/路径不同但必要资源完全匹配 | 不因路径或平台名称单独拒装；其他平台运行仍未验证 |
| 源哈希未知、资源大小与分块吻合、没有冲突备份 | 可主动选择「尝试强制安装」，风险确认默认否 |
| 必要资源缺失、结构不同、备份冲突、临时解码或目标校验失败 | 拒绝，不覆盖 |

「尝试强制安装」先在系统临时目录试构建，保持 VCDIFF 窗口校验，并独立检查预期大小与固定 SHA-256。未知版本可能漏译、显示异常、无法启动或与旧存档不兼容，且可能包含其他修改。只有得到确切预期结果且能保存当前文件才提交。它不是任意版本适配。恢复入口只处理本安装器识别且所有者文件未改变的状态：常规安装可还原英语原版，试装则恢复试装前的实际 `data.win`。不会修改存档与 Steam 设置。命令行试装必须显式使用 `--try-force "游戏目录" --accept-risk`。

### 空间与验证

- ZIP 约 2.4 MiB。正常或试装后保留原文件，额外约 26.3 MiB。常规安装器检查游戏盘至少 65 MiB 可用；试装检查游戏盘及系统临时盘各至少 70 MiB 可用（同盘也须满足），均不含游戏本体。
- 已在本地副本验证原版、旧版升级、重复安装与原版还原；模拟未知资源试装成功后精确恢复，另测试不确认、解码失败和不匹配结构均不覆盖。模拟通过不代表支持对应的其他游戏版本。
- 下述示例如提供，为早期版本的玩家实机截图，不是 v33 验收。v33 未启动游戏；未覆盖全剧情、双向读档、Steam 云同步与成就，也未验证 GOG/Epic。

### 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有；中文译文采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)；字体使用 Fusion Pixel Font 10px / 12px，遵循 SIL Open Font License 1.1。随包工具的许可证见 ThirdParty。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。

### 玩家实机截图（较早试玩版）

截图用于展示实际游戏界面，保留反馈标注，不代表 v33 实机验收。

![对白界面](screenshots/dialogue.png)
![地图界面](screenshots/map.png)
![商店和交易界面](screenshots/shop.png)
