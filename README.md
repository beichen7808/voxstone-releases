# 语砚 VoxStone 内测下载

本地 Whisper 语音输入工具：按快捷键说话，再按一次结束，文字自动输入到当前光标位置。语音识别在本机完成，录音不上传。

本仓库只存放编译好的安装包，源码在私有仓库维护。

## 下载

| 平台 | 文件 | 大小 |
| --- | --- | --- |
| macOS（Apple Silicon / Intel） | [VoxStone-macos-1.4.3-beta.1.dmg](https://github.com/beichen7808/voxstone-releases/releases/download/beta-2026-12-07/VoxStone-macos-1.4.3-beta.1.dmg) | 8.0 MB |
| Windows 10/11 x64 | [VoxStone-win-x64-0.1.1-beta.zip](https://github.com/beichen7808/voxstone-releases/releases/download/beta-2026-12-07/VoxStone-win-x64-0.1.1-beta.zip) | 102 MB |

SHA256：

```text
2d40d6b86a85ab11c4c2f7489e1ae53e51e8eabc056b7ef1d9576b54c08dcabc  VoxStone-macos-1.4.3-beta.1.dmg
ebcaa471b29e80e9166d5cfc360567d76e68590364a111256e0ae8a449c0f6c9  VoxStone-win-x64-0.1.1-beta.zip
```

## macOS 安装

1. 下载 DMG，双击打开，把「语砚 VoxStone」拖进 Applications。
2. 首次打开如果提示“无法验证开发者”：打开 系统设置 → 隐私与安全性，点“仍要打开”。
3. 授予麦克风和辅助功能权限。
4. 首次使用需要下载模型，之后可完全离线。

## Windows 安装

1. 下载 zip 后先解压，不要直接在压缩包里运行。
2. 双击 `VoxStone.App.exe`；如果 SmartScreen 提示，点“更多信息 → 仍要运行”。
3. 托盘出现图标后，在设置里下载模型。
4. 按 `Ctrl+Alt+K` 开始录音，再按一次结束，文字会输入到当前窗口。
5. 如果目标软件以管理员身份运行，Windows 会阻止文字输入，请用普通权限打开目标软件。

## 反馈

遇到问题请提供：设备型号、系统版本、App 版本、操作步骤、录屏或截图。Windows 用户请额外双击文件夹里的 `diagnose.cmd`，把桌面生成的诊断包一起发回。

诊断包只包含系统信息、设置和日志，不包含录音和识别文字。
