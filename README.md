# 航迹档案 · 发布与下载

航迹档案（FlightArchive）是一款 Windows 桌面端的个人飞行记录工具：把每一次起降记在本机，不需要登录，也不上传。适用于微软模拟飞行2024（MSFS2024）。

**本仓库只存放官方安装包与发版信息，不包含源代码。** 源码仓库暂未公开。

## 下载

前往 [Releases](https://github.com/AXiu920/FlightArchive-Releases/releases) 下载最新版本：

| 文件 | 说明 |
| --- | --- |
| `FlightArchive-<version>-x64-setup.exe` | Windows 10 / 11 x64 安装包 |
| `FlightArchive-<version>-x64-setup.exe.sha256.txt` | 安装包 SHA-256 校验值 |

> 推荐从本仓库的 Releases 页面或官网下载页下载；请勿使用来源不明的第三方链接。
> 官网下载：https://flight.42club.net/download

最新版本以 [Releases](https://github.com/AXiu920/FlightArchive-Releases/releases) 页面为准。

> **旧版本说明**：v0.1.4 之前的安装包不再提供下载，仅保留更新日志：[flight.42club.net/changelog](https://flight.42club.net/changelog)。

## 安装

1. 在 Releases 页下载对应版本的 x64 安装包。
2. 双击运行，按向导完成安装：欢迎页 → 许可协议 → 选择目录 → 安装。
3. 首次启动如果系统缺少 WebView2 运行时，安装程序会提示联网安装；也可以自行安装 Microsoft Edge WebView2 Evergreen Runtime。
4. 默认安装到 `%LOCALAPPDATA%\Programs\FlightArchive`，按当前用户安装，不需要管理员权限。
5. 数据默认存放在 `%LOCALAPPDATA%\FlightArchive\data`；卸载时可以选择是否同时删除数据。

### 系统要求

| 项 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11 x64 |
| 运行时 | WebView2 Runtime（安装包会自动处理） |
| 磁盘 | 安装后约 300 MB |

## 校验安装包

每个安装包旁都提供 `.sha256.txt`。下载后在 PowerShell 中运行：

`Get-FileHash .\FlightArchive-0.1.4-x64-setup.exe -Algorithm SHA256`

把输出与 `.sha256.txt` 里的 `SHA-256:` 对比；不一致请不要安装。

## 升级与回滚

- 直接运行新版本安装包覆盖安装即可；档案、轨迹、草稿与设置会保留。
- 旧版本仍可在 Releases 中下载；如遇问题可以回装旧版。
- 数据目录可在应用内「设置」中查看或迁移。

## 授权与致谢

航迹档案是**闭源软件**，版权归 42club.net 与大连际盛网络科技文化有限公司所有。未经版权所有者明确授权，不得复制、修改、再分发或用于商业用途。安装时需接受最终用户许可协议（EULA）。

本软件包含的字体、地图、天气等第三方组件按其各自许可证提供，详见应用内「设置 → 关于 → 版权与开源致谢」。

## 反馈

- 问题反馈：请在本仓库提交 [Issue](https://github.com/AXiu920/FlightArchive-Releases/issues)
- 授权咨询：ssl2856@outlook.com
- 提交问题时请附上：版本号、Windows 版本、复现步骤；如有日志或截图更好。

---
