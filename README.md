# 易开 FTP v1.0

面向 Windows 的免费中文文件传输工具。左侧浏览本地文件，右侧浏览服务器，下方同时显示传输队列和会话日志。

**[下载 Windows x64 免安装版](https://github.com/bluesailor/yikai-ftp/releases/download/v1.0/YikaiFTP-1.0-windows-x64.zip)** · [版本记录](https://github.com/bluesailor/yikai-ftp/releases) · [反馈问题](https://github.com/bluesailor/yikai-ftp/issues)

解压后运行 **YikaiFtpGo.exe**。本仓库仅提供软件及使用说明。GitHub 自动生成的 Source code 压缩包仅包含本页和截图。

![易开 FTP 主界面](workspace.jpg)

## 第一次传输

1. 在「站点管理」新建站点。支持 FTP、显式和隐式 FTPS、SFTP。优先使用加密协议，使用 SFTP 时请核对服务器 SHA256 主机密钥指纹。
2. 连接后核对目标目录。远端起始目录留空时进入登录目录。网站文件请上传到服务商指定的网站目录。
3. 从左侧选择文件或文件夹上传，从右侧选择项目下载。核对队列后点击「开始」。支持暂停、继续和重试。
4. 在「传输规则」选择同名文件处理方式、排除规则或 SHA256 校验。默认排除 .git、.env 等项目，修改仅影响新任务。

| 站点管理 | 传输规则 |
| --- | --- |
| ![站点管理](sites.jpg) | ![传输规则](rules.jpg) |

配置保存在 %LOCALAPPDATA%\YikaiFtpGo。站点导出不包含密码。反馈问题时请隐藏账号、路径和服务器信息。

本版未进行数字签名。请在发行页核对下载包的 SHA256。
