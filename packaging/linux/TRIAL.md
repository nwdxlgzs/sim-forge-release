# Linux 安装与启动

核对日期：2026-12-02，通用应用包0.1.0-dev.293；Linux deb桌面入口修订0.1.0-dev.293.1。当前ZIP和deb均已通过归档校验，28个ELF满足本次兼容策略；尚未在UOS V20E实际安装或运行。历史测试不能替代本机启动结果。

使用同一版本的 ZIP 或 deb 即可。默认启用 Chromium 沙箱并遵循 GPU 屏蔽列表，不必预先选择四种启动包。

deb 可用系统图形安装器或 `sudo apt install ./sim-forge-linux-x64-<版本>.deb` 安装。安装器配置应用菜单和图标，再以普通用户创建桌面快捷方式，并尝试配置 SUID helper。桌面快捷方式失败会输出诊断；菜单入口与桌面文件分别检查。helper 配置失败不会中断安装；不要使用 root 运行编辑器。ZIP 解压后执行 `sh launch.sh`，也可直接双击 `sim-forge`。图形 ZIP 解压器遗漏的启动器执行权限由脚本修复。

## 桌面快捷方式

deb桌面入口修订为dev.293.1，程序二进制、插件和模型仍是dev.293。支持中文及自定义XDG桌面目录；安装、登录和启动时在普通用户权限下处理，不执行用户配置。主动删除或自行修改的快捷方式保留。需要明确恢复时，以普通用户执行 `sim-forge --repair-desktop-shortcut`。此命令不启动编辑器；若XDG桌面被设置为用户主目录，视为关闭桌面图标，继续使用应用菜单。安装脚本的文件创建回归不能替代UOS实机桌面验收。

## 自动兼容

1. 启动先检查用户 namespace 和经过校验的沙箱 helper。条件不足时重试一次 `--no-sandbox`；Chromium 在启动早期明确报出沙箱致命错误时也有一次受限重试。普通应用崩溃不会触发关闭沙箱。
2. 图形先使用默认驱动，执行 WebGL 1/2 的实际着色器绘制和像素回读。失败时仅尝试一次 `--ignore-gpu-blocklist`，通过三轮验证后保留；失败或验证崩溃不会循环重试。
3. GPU 仍无法工作时使用随包的 SwiftShader 软件渲染。它通过 CPU 绘制，3D 帧率可能降低，CPU 占用和耗电可能增加。进入软件后右下角提示可打开“浏览器与调试”设置，查看状态并选择下次启动重新检测默认 GPU。SwiftShader 本身仍不可用时保留二维编辑，明确提示 3D 不可用。

无沙箱模式会减少浏览器进程隔离；设置页提供修复指导。ZIP 用户可在应用目录执行 `sudo sh setup-sandbox.sh`，它只安装摘要、权限和父目录均校验的 helper。然后以普通用户重新启动。也可执行 `sh launch.sh --check-sandbox` 只检查条件。手动指定的 `--no-sandbox` 需自行移除。额外的四种 launch 脚本仅供主动排查问题，普通启动不需要选择。

## 路径与兼容性

deb 安装程序到 `/usr/lib/sim-forge`。普通用户的设置、插件、扩展和固件备份在 `${XDG_DATA_HOME:-~/.local/share}/sim-forge/application/`；迁移时保留该目录。升级只更新未修改的内置包，保留用户修改、删除记录和全部备份。卸载不删除用户数据。ZIP 使用应用同级目录及 `settings.json`。

原生服务和多数工作进程采用静态 musl；CEF 桌面、系统凭据和 AI 辅助进程使用 glibc。桌面构建基线为 glibc 2.28，打包检查全部携带 ELF 的直接符号需求，deb 要求 `libc6 >= 2.28`。不需要 Node.js 或宿主 Python。需要 x86_64 Linux 图形桌面、GTK3、NSS、ALSA、GBM、X11/XWayland 等 CEF 系统库。当前优先兼容 UOS V20E；不要为安装软件替换系统 libc。

证书使用 `/etc/ssl/certs`，系统密钥需要已解锁的 Secret Service。发行验证若标记 `cross-build-only`，表示在 Windows 交叉编译并检查 ELF、资源和归档，未声称在 UOS 实际安装运行。Windows 的界面验收单列。
