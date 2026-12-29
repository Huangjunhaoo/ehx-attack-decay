# EHX Attack Decay 0.6.5

[下载 Mac 安装包](https://github.com/Huangjunhaoo/ehx-attack-decay/releases/download/v0.6.5/EHX-Attack-Decay-AU-0.6.5-Mac.zip) · [SHA-256](https://github.com/Huangjunhaoo/ehx-attack-decay/releases/download/v0.6.5/EHX-Attack-Decay-AU-0.6.5-Mac.zip.sha256) · [发布说明](https://github.com/Huangjunhaoo/ehx-attack-decay/releases/tag/v0.6.5)

Apple Silicon · macOS 15.6 及以上 · AUv2，单一无 NAM 版本。

修正了宿主重置后残留旧声音的问题。保留原无 NAM 版的五个参数、界面布局、声音处理和预设格式。旧无 NAM 工程仍按原内部标识加载。使用旧 NAM 版的工程需要恢复旧插件才能继续使用该模型。

## 安装

退出音频宿主，解压后运行 Install.command。安装器检查签名，备份并移出当前用户目录下两个旧组件，只安装 EHX Attack Decay.component。重新打开宿主，必要时重新扫描 AU。软件为本机签名，未经 Apple 公证。

备份在 ~/Library/Application Support/Chicken Chukka/Plugin Backups/ 下。需要回滚时请退出宿主，移出新版，再将备份里的旧组件移回 ~/Library/Audio/Plug-Ins/Components/ 并去掉文件名末尾的 .bak。不要覆盖个人预设。

也可以手动先移出旧版，再复制单个新组件。安装不会写入预设、设置和音频文件。

本次 AU 源码、JUCE 许可与构建说明在安装包的 Source 目录内。
