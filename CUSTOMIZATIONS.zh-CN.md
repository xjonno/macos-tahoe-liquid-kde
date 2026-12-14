# T460 定制说明

本仓库基于 [macos-tahoe-liquid-kde](https://github.com/lestercorderomurillo/macos-tahoe-liquid-kde) v0.108.0（GPL-3.0），在源码树中合入了以下本地改进：

1. **启动器右键“添加到程序坞”**
   - `launcher/contents/code/tools.js`：在应用右键菜单中增加“添加到程序坞”动作。
   - `launcher/contents/ui/AppGridViewDelegate.qml`、`AppListViewDelegate.qml`：拦截该动作并调用 `kicker.addToDock()`。
   - `launcher/contents/ui/main.qml`：新增 `addToDock()`，通过共享的 `DockMetrics.cells` 找到程序坞任务栏并调用 `addLauncher()`，实时固定到 Dock。
2. **程序坞不再显示“最近使用应用”**
   - `dockseparator/contents/ui/main.qml`：`showRecentApps` 固定为 `false`，分隔线右侧只保留程序坞固定项与废纸篓。
3. **废纸篓修复**
   - `trashcan/contents/ui/main.qml`：打开废纸篓改用 `gio open 'trash:/'`（原 `Qt.openUrlExternally("trash:/")` 在部分系统上静默失败）；移除右键菜单中的“配置废纸篓”。

## 安装

要求 KDE Plasma 6.6+、Python 3.10+ 与 PyQt6，并具有 `sudo` 权限。

```bash
git clone --filter=blob:none https://github.com/xjonno/macos-tahoe-liquid-kde.git macos-tahoe-liquid-kde
cd macos-tahoe-liquid-kde
./installer
```

再次运行 `./installer` 可更新或卸载。

## 说明

- 本仓库只包含主题本体及上述修改，不包含个人 Dock 应用列表、壁纸选择等个性化配置；这些可在安装器中自行选择。
- 修改源码后如遇 `Stale component hashes` 提示，可执行 `python3 src/scripts/component_manifest.py --write` 刷新 `component-hashes.json`。
- 保留上游版权与许可证声明（GPL-3.0）。
