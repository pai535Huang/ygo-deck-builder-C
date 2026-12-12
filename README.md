# YGODBR

YGODBR 是面向 Linux 的游戏王卡组编辑器，基于 GTK 4 和 libadwaita。

![YGODBR 主界面，展示闪刀姬卡组、卡片预览和搜索结果](screenshot-sky-striker.png)

- 在线查卡，也可开启「离线数据」下载卡库并使用进阶筛选。支持先行卡和中英文界面。
- 拖放编辑卡组、切换异画，支持 OCG、TCG、亚洲英文和简体中文禁限卡表，以及 GENESYS 计分。
- 导入和导出 `.ydk` 文件或 [YGO-DA 卡组链接](docs/deck-url.md)，也可导出 PDF 卡表。

## 构建与运行

需要支持 C11 的编译器、Meson ≥ 0.59、Ninja、GTK ≥ 4.14 和 libadwaita ≥ 1.5。以下命令适用于 Ubuntu 24.04。

```sh
sudo apt install build-essential meson ninja-build pkg-config libglib2.0-dev \
  libgtk-4-dev libadwaita-1-dev libjson-glib-dev libsoup-3.0-dev \
  libgdk-pixbuf-2.0-dev libarchive-dev libsqlite3-dev libxml2-dev
```

在仓库根目录执行以下命令。

```sh
meson setup build
meson compile -C build
./build/src/ygo-deck-builder
```

运行测试用 `meson test -C build`。

## 安装与数据目录

执行 `sudo meson install -C build` 安装程序和桌面启动项。卸载时执行 `sudo ninja -C build uninstall`。

从构建目录运行和安装后运行都使用以下 XDG 目录。启动前可设置对应的环境变量更改存储位置。

| 用途 | 环境变量 | 默认目录 |
| --- | --- | --- |
| 配置 | `XDG_CONFIG_HOME` | `~/.config/ygo-deck-builder/` |
| 卡库与禁限卡表 | `XDG_DATA_HOME` | `~/.local/share/ygo-deck-builder/` |
| 缓存 | `XDG_CACHE_HOME` | `~/.cache/ygo-deck-builder/` |

## Ubuntu 24.04 打包

在 GitHub Actions 的 **Ubuntu deb** 工作流中选择 **Run workflow**，可下载
`ubuntu-24.04-amd64` 构建产物。Pull Request 也会执行打包和安装检查。
这两种方式均不会发布 Release。

发布前同步更新 `meson.build` 中的版本和 `debian/changelog` 顶部的版本。
例如 Meson 版本为 `0.2.6` 时，Debian 首次打包版本为 `0.2.6-1`。
提交并推送更改后，推送对应的 Git 标签（如 `v0.2.6`）即可触发发布。
工作流会检查三个版本是否匹配，构建成功后将 deb 附加到同名 Release。
若 Release 尚不存在则自动创建，已存在的同名附件不会被覆盖。

也可以在 Ubuntu 24.04 的仓库根目录执行以下命令。

```sh
sudo apt-get update
sudo apt-get install -y build-essential dpkg-dev fakeroot
sudo apt-get build-dep -y ./
dpkg-buildpackage -us -uc -b
```

生成的 deb 位于仓库上一级目录。在 amd64 上安装当前版本可执行
`sudo apt install ../ygo-deck-builder_0.2.6-1_amd64.deb`。

## 许可证

[MIT](LICENSE)
