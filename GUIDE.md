# 豆豆体验指南

## 首次打开

1. 下载 [桌面体验包](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Desktop-0.4.0-preview.zip)，完整解压。GitHub 自动生成的 Source code 压缩包只包含展示页资料。
2. 用桌面版 Chrome 或 Edge 打开 `DotDot.html`，需要浏览器支持 WebGL 2。基础体验无需安装 Node.js、模型或头显。
3. 在双门房间输入「找绿门」，再输入「把它旁边的窗也圈起来」「只留窗户」。拖动环视，按 WASD 移动，R 回正。目标离开视野时，点边缘光晕转向目标。
4. 切换到无门房间，再试「找门」。点书桌，问「它上面有什么」。右侧抽屉可调整豆豆的颜色、飞行和工具表现。

## 先用鼠标试手势

在「手部交互」里点「用鼠标体验」。移动鼠标定位，按住左键使用，松开停止。用 0 到 4 切换拿起、指向、画笔、放大镜和橡皮。按 L 固定镜片，在镜内按住左键标注，再按 L 收起。

## 使用摄像头

以下启动脚本适用于 Windows x64。安装 [Node.js](https://nodejs.org/) 后再运行，测试环境为 Node.js 24。使用期间保留命令行窗口，完成后按 Ctrl+C 停止服务。

- **电脑摄像头**　双击 `DotDot-Hands.cmd`，在打开的本机页面进入手部交互，选择摄像头并授权。
- **安卓后摄**　可先安装 [豆豆取景器 0.3.7](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Viewfinder-0.3.7-preview.apk)，在手机上单独检查手势。体验版使用独立包名 `dev.dotdot.handview.showcase`，与研发版的数据分开。

### 将安卓取景器接到电脑

1. 在电脑安装 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)，将含有 `adb.exe` 的目录加入 PATH。在新终端确认 `adb version` 可运行。
2. 用数据线连接一台安卓手机，开启 USB 调试，仅对自己信任的电脑授权。运行 `adb devices` 确认状态为 `device`。
3. 双击 `DotDot-USB.cmd`，在电脑打开的手部交互面板点「连接手机 · USB」。若浏览器没有自动打开，访问 `http://127.0.0.1:4187/#hands`。
4. 在取景器中点「连接电脑」，输入电脑显示的六位配对码，开启后摄。把手机朝向手前方，模拟头显视角。配对码随页面会话变化。
5. 结束后断开取景器，关闭服务。若要移除本次建立的转发，可运行 `adb -d reverse --remove tcp:4187`，不再调试时关闭 USB 调试。

| 手势 | 作用 |
| --- | --- |
| 张开五指 | 唤醒豆豆或结束已锁定的工具 |
| 拇指与食指比 OK | 光线指向 |
| 拇指、食指、中指自然合拢 | 握笔书写 |
| 竖起拇指 | 放大局部 |
| 握拳 | 擦除笔迹 |

手势稳定后再移动。切换工具前先张开五指。双手协作仍在实验中，可试一手竖拇指，另一手握笔。遮挡、弱光或手快速交叉可能导致识别跳动。先试单手，再使用个人校准。

## 可选的本地视觉实验

基础体验和手势都不需要这一步。在解压目录用 Python 3.11 或更高版本运行 `python scenes\setup_vision.py`。脚本联网下载并校验 llama.cpp Windows x64 CPU 版和 SmolVLM-256M 的模型文件，需要额外磁盘空间。下载完成后双击 `DotDot-AI.cmd`，使用手机时改用 `DotDot-USB-Vision.cmd`。本机页面使用端口 4186，推理服务使用 4197。

本地模型用于分析演示场景截图，可能误识别小物体。没有安装模型时仍可体验基础指向。浏览器的「说一句」需要额外授权，支持情况取决于浏览器和网络环境，随时可以改为键盘输入。

## 反馈与校验

可在 PowerShell 中用 `Get-FileHash .\DotDot-Desktop-0.4.0-preview.zip -Algorithm SHA256` 与同一版本的 SHA256SUMS.txt 对照。遇到问题请在 [Issues](https://github.com/scilabcorr1-rgb/DotDot-Showcase/issues) 留下浏览器、系统、操作步骤与实际现象，发图前请遮住配对码、设备序列号和私人画面。
