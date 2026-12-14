# macos-tahoe-liquid-kde（T460 定制版）安装指南

本文档说明如何在其他电脑上安装这套已配置好的 KDE 桌面主题（基于 [macos-tahoe-liquid-kde](https://github.com/lestercorderomurillo/macos-tahoe-liquid-kde) v0.108.0 的 T460 定制版）。

本定制版已内置以下改进，**安装后无需再手动修改文件**：

- 启动器应用右键菜单新增 **“添加到程序坞”**，点击实时固定到 Dock；
- 程序坞分隔线右侧不再显示“最近使用应用”图标；
- 废纸篓打开改用 `gio open 'trash:/'`（修复右键“打开”无效的问题），并移除“配置废纸篓”菜单项。

---

## 一、安装前准备

### 1. 系统要求

| 项目 | 要求 |
| --- | --- |
| 桌面环境 | KDE Plasma **6.6 或更高版本**（Wayland 会话） |
| 发行版 | Arch / CachyOS / Manjaro / EndeavourOS / Garuda / Fedora / Nobara / openSUSE Tumbleweed / KDE neon / Debian testing 或 sid 等；NixOS 仅支持实验性 flake |
| Python | Python 3.10 及以上 |
| PyQt6 | 用于启动图形安装程序 |
| 权限 | 拥有可通过 `sudo` 安装系统软件包的账户 |
| 网络 | 安装过程需要联网下载依赖和可选特效 |

> 说明：本项目为上游实验性项目，官方建议先在相同发行版、相同 Plasma 版本的虚拟机中测试。安装器会安装系统软件包并调整桌面配置。

### 2. 准备仓库地址

使用发布者 fork 后的仓库地址：

```text
https://github.com/xjonno/macos-tahoe-liquid-kde.git
```

如果 PyQt6 未安装，请先用发行版包管理器安装（例如 Arch：`sudo pacman -S python-pyqt6`，Debian/Ubuntu：`sudo apt install python3-pyqt6`，Fedora：`sudo dnf install python3-pyqt6`）。

---

## 二、安装步骤

### 1. 克隆定制版仓库

```bash
git clone --filter=blob:none https://github.com/xjonno/macos-tahoe-liquid-kde.git macos-tahoe-liquid-kde
cd macos-tahoe-liquid-kde
```

> 仓库默认分支为 `dev`，直接克隆即可；不要克隆上游 `lestercorderomurillo/macos-tahoe-liquid-kde`，那是未包含本定制改动的原版。

### 2. 运行图形安装程序

```bash
./installer
```

安装器会以图形向导方式运行，大致流程：

1. 检查系统和依赖，自动安装缺少的软件包（会请求 `sudo` 密码）；
2. 选择需要的主题选项和附加组件（按向导勾选即可）；
3. 写入主题文件、编译/安装所需插件（首次可能需要几分钟）；
4. 完成后按提示注销或重新登录，使主题完全生效。

### 3. 重启会话

安装完成后注销当前桌面会话并重新登录（或重启电脑），让面板、程序坞和启动器加载新的配置。

---

## 三、安装后检查

重新登录后确认以下功能：

1. **程序坞**：底部显示 macOS 液态玻璃风格 Dock；
2. **启动器**：打开应用列表，在任意应用上右键，菜单中应有 **“添加到程序坞”**；点击后该应用图标出现在 Dock 上；
3. **分隔线**：Dock 分隔线右侧只有固定项和废纸篓，没有“最近使用应用”图标；
4. **废纸篓**：右键菜单只有 **Open（打开）** 和 **Empty Trash（清空回收站）**，点“打开”能弹出文件管理器的回收站窗口。

说明：安装包只包含主题本体和上述改动。你的 Dock 固定应用列表、壁纸、显示器布局等个人配置不在发布包内，按自己需要在安装器或系统设置中选择即可。

---

## 四、更新与卸载

- **更新**：进入仓库目录，拉取最新代码后再次运行安装器：

  ```bash
  cd macos-tahoe-liquid-kde
  git pull
  ./installer
  ```

- **卸载 / 恢复**：再次运行 `./installer`，在安装器中选择卸载或恢复设置（上游安装器支持设置备份与卸载恢复）。

---

## 五、常见问题

**Q1：启动 `./installer` 报错找不到 PyQt6？**
安装系统对应的 PyQt6 软件包后重试，例如：

```bash
# Arch / CachyOS / Manjaro
sudo pacman -S python-pyqt6
# Debian / Ubuntu / KDE neon
sudo apt install python3-pyqt6
# Fedora
sudo dnf install python3-pyqt6
```

**Q2：提示 Plasma 版本过低？**
本项目需要 KDE Plasma 6.6 及以上版本。请先升级桌面环境，或换用满足要求的发行版。

**Q3：安装过程中要求输入密码？**
安装器需要用 `sudo` 安装系统依赖和编译插件，属于正常行为。

**Q4：安装后没有看到“添加到程序坞”等改动？**
确认你克隆的是定制版 fork 仓库，而不是上游仓库；安装完成后确认已注销并重新登录。可以检查 `~/.local/share/plasma/plasmoids/org.kde.mac-tahoe-liquid-kde.launcher/contents/code/tools.js` 中是否包含 `_dock_add`。

**Q5：修改源码后出现 `Stale component hashes` 提示？**
说明组件哈希清单过期，运行以下命令刷新后重试：

```bash
python3 src/scripts/component_manifest.py --write
```

**Q6：其他发行版只要 KDE 版本一样就能装吗？**
不是只看 Plasma 版本。需要计算机能提供 Plasma 6.6+、Qt6/KF6，并具备 Python 3.10+、PyQt6、`sudo` 和联网条件；GNOME、Xfce 等其他桌面环境不适用。

---

## 六、附录：发布者推送到 GitHub 的步骤

如果要把这套定制版发布给其他人，可按以下步骤把改动推到自己的 fork 并发布 Release。

### 1. Fork 上游仓库

打开 `https://github.com/lestercorderomurillo/macos-tahoe-liquid-kde`，点击 **Fork**。

### 2. 把定制改动应用到 fork

定制改动已推送到 `https://github.com/xjonno/macos-tahoe-liquid-kde` 的 `dev` 分支，无需再手动打补丁；发布新版本时在 fork 仓库的 **Releases → Create a new release** 中填写 tag（例如 `v0.108.0-t460`）和说明即可。别人按本文档“二、安装步骤”安装。

原始补丁备份在 T460 的 `~/t460-theme-custom.patch`，如需重新应用到全新 fork，可执行：

```bash
cd ~
git clone --filter=blob:none git@github.com:xjonno/macos-tahoe-liquid-kde.git mtlk-fork
cd mtlk-fork
git apply ~/t460-theme-custom.patch
cp ~/macos-tahoe-liquid-kde/CUSTOMIZATIONS.zh-CN.md .
cp ~/macos-tahoe-liquid-kde/INSTALL.zh-CN.md .
# 刷新 component-hashes.json 中 launcher / dockseparator / trashcan 三项哈希后提交
git add -A && git commit -m "T460 customizations" && git push origin HEAD
```

### 3. 发布 Release

在 GitHub 的 fork 仓库页面进入 **Releases → Create a new release**，选择目标分支 `dev`，填写 tag（例如 `v0.108.0-t460`）和说明；别人即可按本文档“二、安装步骤”安装。

> 许可证提示：上游项目为 GPL-3.0，必须保留源码中的版权与来源声明，不得删除文件头部的版权声明；发布说明中注明基于上游 v0.108.0 及修改内容。
