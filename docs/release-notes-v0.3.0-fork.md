# openOfficeTab 0.3.0（fork 构建 / fork build）

基于上游 [xlennart/openOfficeTab](https://github.com/xlennart/openOfficeTab) v0.3.0 的构建，保留本项目自有更新通道与反馈入口。

## 简体中文

- 文档多时自动压缩并换行，默认最多 4 行，可选 2–6 行或单行滚动；三个操作按钮位于末行，仍可拖动单个标签右缘调宽。
- 新增首次设置引导，预览分组方式、外观、位置和关闭习惯；升级保留已有设置。
- Word、Excel、PowerPoint 可手动组成窗口内混合标签组（实验），同步宽度与整组最小化、最大化、还原和移动。分组仅在当前会话有效。
- 精简标签栏菜单，完整偏好集中到“标签设置”；功能区和管理中心提供混合组入口，保留本地图标。
- 普通及 Strict PPTX 重命名保持文稿打开；其他支持格式仍需关闭重开，可能重置撤销历史。
- 纳入安装阶段提示、脱敏诊断导出、GitHub 反馈入口、自动化退出清理修订，以及 Beta.4 后补的英文“文档列表”提示。
- 统一 EXE/ZIP 包含 x86 和 x64 Office 插件，按实际 Office 位数选择。

本构建的更新检查指向本仓库（IamNewHands/openOfficeTab）的发布页，不请求第三方镜像；安装包仍带 x86/x64 双载荷。

上游验证记录（同一份代码）：[validation-v0.3.0](https://github.com/xlennart/openOfficeTab/blob/main/docs/validation-v0.3.0.md)。32 位 Office 在 VMware Windows 11 LTSC 26100 x64 / Microsoft 365 Apps 16.0.20625.20142 x86 中测试；64 位 Office 在 Windows 11 26300 宿主机测试。这不代表覆盖所有 Office 版本，也不宣称所有间歇性后台进程或窗口问题已彻底解决。

升级前保存并退出全部 Office 和管理中心。问题请附复现步骤、Office 版本与位数；可先审阅导出的脱敏诊断再自行提交。程序不自动上传日志。

## English

Fork build of upstream [xlennart/openOfficeTab](https://github.com/xlennart/openOfficeTab) v0.3.0, keeping this repository's own update channel and feedback links.

- Dense tabs compress and wrap automatically: up to four rows by default, configurable from two to six, or single-row scrolling. The three action controls stay on the final row; individual tabs remain resizable by their right edge.
- A setup guide previews grouping, appearance, placement and closing preferences. Upgrades preserve existing settings.
- Manually combine Word, Excel and PowerPoint documents into an in-window mixed Office group (experimental), sharing widths and group minimize/maximize/restore/move behavior. Groups last for the current session.
- Streamlined tab-bar menus put full preferences under **Tab settings**. The Ribbon and management center offer mixed-group entries with local icons.
- Renaming regular and Strict PPTX files keeps the presentation open. Other supported formats may close and reopen, resetting undo history.
- Includes installation-stage messages, redacted diagnostic export, GitHub feedback links, automation shutdown/cleanup improvements, and the English document-list tooltip fixed after Beta.4.
- One EXE/ZIP contains x86 and x64 Office add-ins, selected by actual Office bitness.

Update checks in this build point at this repository's releases; no third-party mirrors are contacted.

Upstream validation record for the same code: [validation-v0.3.0](https://github.com/xlennart/openOfficeTab/blob/main/docs/validation-v0.3.0.md). 32-bit Office was tested in VMware on Windows 11 LTSC 26100 x64 with Microsoft 365 Apps 16.0.20625.20142 x86; 64-bit Office on a Windows 11 26300 host. This does not cover every Office version or establish that all intermittent background-process or window issues are resolved.

Save and exit all Office applications and the center before upgrading. Report issues with reproduction steps and Office version/bitness; review exported redacted diagnostics before attaching them. Logs are never uploaded automatically.
