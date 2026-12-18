忍者替身计时器 Android 工程

当前功能：
- 初始 4 格查克拉（可在 app/src/main/assets/index.html 中修改 MAX）
- 点击“忍术·替身”消耗 1 格查克拉
- 每次替身启动 15 秒冷却，冷却期间按钮禁用
- “补充查克拉”每次增加 1 格，最多 4 格
- “重置本局”恢复 4 格并清除冷却

如何生成 APK：
1. 在电脑安装 Android Studio（含 Android SDK 35）和 JDK 17。
2. 用 Android Studio 打开本文件夹 NinjaSubstituteTimer。
3. 等待 Gradle 同步完成。
4. 选择 Build > Build Bundle(s) / APK(s) > Build APK(s)。
5. APK 通常会生成在 app/build/outputs/apk/debug/app-debug.apk。

说明：此工作环境没有 Android SDK / Gradle 构建工具，因此这里无法直接编译出可安装 APK；工程和可直接预览的 HTML 已一并提供。
