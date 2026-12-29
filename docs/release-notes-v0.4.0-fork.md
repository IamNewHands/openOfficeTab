# openOfficeTab 0.4.0（fork 构建 / fork build）

基于上游 [xlennart/openOfficeTab](https://github.com/xlennart/openOfficeTab) v0.4.0 的构建，保留本项目自有更新通道与反馈入口。

## 简体中文

- 新增可折叠视觉标签组：把标签拖到另一张标签中央，停留到出现提示后松手即可创建或加入分组；点击组名折叠或展开，右键可在标签栏内重命名、改色、新建文档或解散分组。顶部、底部和左右侧栏均支持。
- 混合 Office 标签栏中的同一个视觉组可包含 Word、Excel 和 PowerPoint 文档；重新打开已保存的同一文件时会恢复分组，可将常用组固定到功能区的「固定的标签组」，或设置「启动 Office 时打开」。
- 同一 Office 应用的组可使用「将文档置于同一文件夹…」：默认复制并保留原文件；移动需要确认，仅适用于同一磁盘上的已保存、可写文件；遇到同名文件时会停止并保留已有文件。
- 管理中心改版：「外观与交互」按标签外观、布局与行为、快捷键分栏；设置导入与导出移到「概览」；标签栏菜单可通过「标签设置 → 标签位置」选择停靠方向。
- 纳入 0.3.1–0.3.3 累积更新：界面支持十种语言（插件、安装器、管理中心和更新窗口共享语言设置）；新增左右侧栏、拖动调宽、边缘唤出与收起快捷键；文档列表支持按文件名搜索与键盘切换，快捷键可配置；混合 Office 标签组转为正式功能并支持自动加入；新增自定义标签快捷键、两套独立标签栏配色、管理中心主题和加粗活动标签。
- 统一安装器包含 x86 和 x64 Office 插件，按实际 Office 位数选择载荷。

本构建的更新检查指向本仓库（IamNewHands/openOfficeTab）的发布页，不请求第三方镜像；安装包仍带 x86/x64 双载荷。

上游验证记录（同一份上游代码）：[validation-v0.4.0](https://github.com/xlennart/openOfficeTab/blob/v0.4.0/docs/validation-v0.4.0.md)。64 位 Office 16.0.20625.20142 在 Windows 11 Enterprise 26H2（26300.10251）宿主机测试；32 位 Office 16.0.20625.20254 在 VMware Windows 11 Enterprise LTSC Evaluation（26100）中测试。这不代表覆盖所有 Office 版本，也不宣称所有间歇性后台进程或窗口问题已彻底解决。

升级前保存并退出全部 Office 和管理中心。问题请附复现步骤、Office 版本与位数；可先审阅导出的脱敏诊断再自行提交。程序不自动上传日志。

## English

Fork build of upstream [xlennart/openOfficeTab](https://github.com/xlennart/openOfficeTab) v0.4.0, keeping this repository's own update channel and feedback links.

- Collapsible visual tab groups: pause over the middle of another tab and release when prompted to create or join a group. Click the group name to collapse or expand it; right-click to rename it in place, change its colour, create a document in the group, or ungroup it. Works on the top, bottom and side tab bars.
- In a mixed Office tab bar, one visual group can contain Word, Excel and PowerPoint documents. Reopening a saved file restores its group; pin frequently used groups under **Pinned groups** on the ribbon, or enable **Open when Office starts**.
- For a group within one Office app, choose **Collect documents in one folder…**. Copy is the default and keeps the originals; moving requires confirmation and applies to saved, writable files on the same drive. A name conflict stops the operation and preserves the existing file.
- Reorganized management center: appearance, layout and behavior, and shortcuts have separate tabs; settings import and export live in **Overview**; choose a docking direction under **Tab settings → Tab position** in the tab bar menu.
- Includes the cumulative 0.3.1–0.3.3 updates: ten interface languages sharing one preference across the add-in, installer, center and updater; left and right side bars, drag resizing, edge reveal and a collapse shortcut; tab search by file name with keyboard switching and a configurable shortcut; stable mixed Office groups with automatic joining; custom tab shortcuts, two separate-panel palettes, center theme and bold active tabs.
- One installer contains both x86 and x64 Office add-ins, selected by actual Office bitness.

Update checks in this build point at this repository's releases; no third-party mirrors are contacted.

Upstream validation record for the same upstream code: [validation-v0.4.0](https://github.com/xlennart/openOfficeTab/blob/v0.4.0/docs/validation-v0.4.0.md). 64-bit Office 16.0.20625.20142 was tested on a Windows 11 Enterprise 26H2 host (26300.10251); 32-bit Office 16.0.20625.20254 in VMware on Windows 11 Enterprise LTSC Evaluation (26100). This does not cover every Office version or establish that all intermittent background-process or window issues are resolved.

Save and exit all Office applications and the center before upgrading. Report issues with reproduction steps and Office version/bitness; review exported redacted diagnostics before attaching them. Logs are never uploaded automatically.
