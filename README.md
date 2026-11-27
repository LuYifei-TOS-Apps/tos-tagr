# Tagr for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open it from the desktop or visit `http://<NAS IP>:19201` on a trusted network. Sign in as `admin` with the generated password in `/data/.admin-password`. Read it in the Tagr container console in Docker Manager. To rotate the admin password, update that protected file and restart Tagr.

In Docker Manager, find the NAS source directory for the container's `/music` mount. Copy audio files there and scan the library from Tagr. Tag and artwork edits write back to those files, so keep a backup of music you want to preserve.

Inside the container, settings, the database and credentials live under `/data`. App Center resolves the Compose bind sources to Tagr's persistent NAS data directory, `/Volume<N>/DockerAppData/tagr/`, where `<N>` is the installed volume number. Docker Manager shows the resolved source path for each mount. Startup and the Tagr server use UID/GID `1000:1000`, which needs write access to both source directories. Preserve the application data when reinstalling to keep the music, database and administrator password. The package disables Tagr Insights. Use an HTTPS reverse proxy for remote access. [TOS Docker development guide §9.3](https://github.com/terramaster-tos/tos-app-pkg-tools/blob/main/TOS%207%20Application%20Development%20Guide/09_Docker_Development.md#93-docker-composeyml-specification)

[Upstream project](https://github.com/suitux/Tagr) · [Upstream AGPL-3.0 license](https://github.com/suitux/Tagr/blob/v1.18.0/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在安装了 Docker Engine 的 TOS 7 上选择对应架构的包。从桌面打开应用，或在可信网络访问 `http://<NAS IP>:19201`。使用 `admin` 登录。在 Docker 管理器的 Tagr 容器控制台读取 `/data/.admin-password`。若要更换管理员密码，请修改受保护的密码文件并重启应用。

容器内的 `/data` 用于配置、数据库和凭据，`/music` 用于音频文件。应用中心将 Compose 左侧的挂载源解析到 NAS 上的应用数据目录 `/Volume<N>/DockerAppData/tagr/`，`<N>` 是安装卷编号。请在 Docker 管理器查看 `/music` 对应的 NAS 源目录，把音乐副本放进去再扫描。标签和封面编辑会写回音频文件，请提前备份原文件。

初始化和 Tagr 服务均使用 `1000:1000`，该账号需要能写入两个挂载源目录。重装时保留应用数据，以继续使用原音乐、数据库和管理员密码。[TOS Docker 开发指南 §9.3](https://github.com/terramaster-tos/tos-app-pkg-tools/blob/main/TOS%207%20Application%20Development%20Guide/09_Docker_Development.md#93-docker-composeyml-specification)

[隐私政策](PRIVACY.md)
