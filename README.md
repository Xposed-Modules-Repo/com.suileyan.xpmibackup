# MiBackup_sly

把「小米备份」的云端存储重定向到你自己的地方——SMB / WebDAV / 自定义脚本 / 8 家云盘 / 直连电脑（mibackpc）。

小米备份的界面和流程完全不变，只是数据不再写进小米云空间，而是落到你自己的 NAS 或网盘。

## 功能

- **11 个传输通道**：SMB、WebDAV、Rhino JS 脚本、139 云盘、百度网盘、阿里云盘、夸克、天翼、123、沃盘、光鸭、Google Drive、PC（mibackpc）
- **多账号 / 多方案**并存，按需切换备份目标
- **账号页显示已用 / 总容量**（7 家真实配额接口）
- **点开账号查看并删除**该云盘上的历次备份
- 大文件切片上传、断点续传、取消即停、失败不删本地源
- 凭据本地加密存储（AES-256-GCM + PBKDF2 600000）

## 兼容

- Android 11 ~ 17
- LSPosed / EdXposed
- 作用域：`com.android.settings`（配置入口）、`com.miui.backup`（DFS 边界重定向）

## 安装

1. 安装 APK
2. 在 LSPosed 中启用模块，勾选 `com.android.settings` 与 `com.miui.backup`
3. 进入系统设置 → 云备份助手，配置目标
4. **装完模块后强制停止「小米备份」再重新打开**，宿主才会加载新代码

## 来源

- 源码（MIT）：https://github.com/suileyan/xpmibackup_sly
- 发布页：https://github.com/suileyan/xpmibackup_sly/releases
