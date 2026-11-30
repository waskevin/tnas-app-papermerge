# Papermerge for TerraMaster TOS

Papermerge  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Papermerge DMS 是自托管文档管理系统，提供文档上传、目录/元数据管理、检索和文档处理能力；正式部署使用 Papermerge Web 容器和 PostgreSQL 数据库。

- 上游项目：https://papermerge.com
- Docker 镜像：papermerge/papermerge:3.5.3（官方镜像）
- 项目仓库：https://github.com/waskevin/tnas-app-papermerge

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 3.5.3，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name papermerge --restart unless-stopped -p 8000:80 -e TZ=Asia/Shanghai papermerge/papermerge:3.5.3
```

官方 Compose 文档要求将媒体目录映射到 `/var/media/pmg` 并设置 `PAPERMERGE__MAIN__MEDIA_ROOT`；本仓库同时持久化 `./media-root` 和 PostgreSQL `./postgres-data`，Web 端口为容器 80。部署时请替换示例密码和密钥。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Papermerge 上游项目许可证为准。

## 相关链接

- 上游：https://papermerge.com
- 镜像：https://hub.docker.com/r/papermerge/papermerge


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
