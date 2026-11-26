# Tagr for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open it from the desktop or visit `http://<NAS IP>:19201` on a trusted network. Sign in as `admin` with the generated password in `/data/.admin-password`. Read it in the Tagr container console in Docker Manager. To rotate the admin password, update that protected file and restart Tagr.

Put copies of your audio files in the TOS application data folder mounted at `/music`. Docker Manager shows the matching NAS path. Scan the library from the Tagr interface. Changes made in Tagr write tags back to the audio files, so keep a backup of music you want to preserve.

Settings, database records and credentials are stored under `/data`. Runtime application processes use UID/GID 1000. The package disables Tagr Insights. Use an HTTPS reverse proxy for remote access.

[Upstream project](https://github.com/suitux/Tagr) · [Upstream AGPL-3.0 license](https://github.com/suitux/Tagr/blob/v1.18.0/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在安装了 Docker Engine 的 TOS 7 上选择对应架构的包。从桌面打开应用，或在可信网络访问 `http://<NAS IP>:19201`。使用 `admin` 登录。在 Docker 管理器的 Tagr 容器控制台读取 `/data/.admin-password`。若要更换管理员密码，请修改受保护的密码文件并重启应用。

将音乐文件的副本复制到挂载至 `/music` 的目录，从界面启动扫描。标签和封面编辑会写回音频文件，请提前备份原文件。应用配置与数据库存放在 `/data`。

[隐私政策](PRIVACY.md)
