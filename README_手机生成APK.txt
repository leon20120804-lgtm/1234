只用安卓手机生成 APK（无需电脑）

此工程已附带 GitHub Actions 云端编译流程。需要 GitHub 账号，手机浏览器即可操作。

1. 下载并解压“忍者替身计时器_安卓工程_手机云编译版.zip”。
2. 在 GitHub 网站登录/注册账号，创建一个新的 Public 或 Private repository。
3. 在仓库页面选择 Add file -> Upload files，把解压后的工程内所有文件和文件夹上传（包括 .github 隐藏文件夹；若手机文件管理器隐藏点开头文件，请开启显示隐藏文件）。
4. 提交上传（Commit changes）。
5. 打开仓库顶部 Actions，选择 “Build Android APK” 工作流，点击 Run workflow。
6. 等待工作流完成，进入该次运行页面底部 Artifacts，下载 NinjaSubstituteTimer-debug-apk.zip。
7. 在手机文件管理器中解压，安装 app-debug.apk。若系统提示，允许浏览器/文件管理器“安装未知应用”。

提示：
- 整个编译发生在 GitHub 云端，手机只负责上传和下载。
- GitHub Actions 对公开仓库通常可免费使用；私有仓库可能受账号额度限制。
- APK 是 debug 测试签名包，个人安装测试使用；不是 Play 商店发布签名包。
- Android 可能要求允许“安装未知应用”。
