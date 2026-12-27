# 豆豆 DotDot

**面向未来轻便 VR/MR 设备的空间交互原型**

「豆豆，帮我找绿门。」两颗小光点从视野一侧飞向门框，画出箭头和轮廓。你转头去看书架，门离开了视野，光晕还留在靠近它的那一侧。点一下光晕，就能转回去。

[下载桌面体验版](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Desktop-0.4.0-preview.zip) · [下载 3 分钟介绍片](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Introduction-v0.4.0.mp4) · [安装与操作](GUIDE.md) · [全部附件与校验值](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/tag/v0.4.0)

[![桌面实录，豆豆用箭头和随门框展开的轮廓指向绿门](images/room.jpg)](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Introduction-v0.4.0.mp4)

## 先用一分钟试试

解压桌面体验包，用 Chrome 或 Edge 打开 **DotDot.html**。不需要头显、摄像头或模型账号。

1. 在双门房间输入「找绿门」，接着说「把它旁边的窗也圈起来」。试试「只留窗户」，看豆豆如何处理上一个指令里的物体。
2. 点书桌，问「它上面有什么」。移动视角，看看哪些标记会被遮住。也可以打开空间记忆，给常用物品起个名字。
3. 点「手部交互 → 用鼠标体验」，按 2 选画笔，按住左键在场景中写字。按 4 换橡皮，擦掉一段试试。

桌面 v0.4.0 提供双门、单门和无门三种自建房间。基础指向使用已知的三维物体、空间关系和指令规则。可选本机视觉模型能尝试解读场景截图，需另行安装。

## 用手机模拟头显视角

把手机后摄朝向手前方，手机识别手势，电脑网页显示工具和笔迹。比 OK 指向物品，三指合拢写字，竖拇指放大，握拳擦除。张开五指结束当前工具。

![手机取景与网页联动，手部示范片段通过本机配对回放驱动网页](images/phone.jpg)

上图来自介绍片，使用手部样片与本机配对回放演示联动。实际使用可通过 USB 传输手部关键点与手势分数。[查看连接步骤](GUIDE.md#将安卓取景器接到电脑)

| 下载 | 大小 | 适合谁 |
| --- | ---: | --- |
| [桌面体验包 v0.4.0](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Desktop-0.4.0-preview.zip) | 9.54 MB | 浏览器基础体验，附 Windows 手势和本地视觉启动脚本 |
| [安卓取景器 v0.3.7](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Viewfinder-0.3.7-preview.apk) | 9.31 MB | Android 8 及以上，配合电脑使用，或单独查看手势 |
| [介绍片 MP4](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Introduction-v0.4.0.mp4) | 129.61 MB | 前段展示原型与联动，后段演示未来设想 |
| [简体中文逐字字幕](https://github.com/scilabcorr1-rgb/DotDot-Showcase/releases/download/v0.4.0/DotDot-Introduction-v0.4.0.zh-CN.srt) | 24.75 KB | 视频已有画面字幕，另附独立字幕文件 |

## 未来，豆豆可以怎样陪你

以下是介绍片中的**概念演示**，尚未在体验版中实现。我们希望豆豆能听懂「这个」指的是什么，也知道什么时候该安静地退到一边。

- **出门前找钥匙**　「我上次把钥匙放哪了？」豆豆指出最近一次看到钥匙的地方，告诉你是什么时候看到的。如果现在看不清，就请你换个角度。
- **做菜时腾出双手**　「下一步呢？」豆豆圈出要用的调料，把用量和计时放在锅边。等你说准备好了，再继续下一步。
- **在窗口间找文件**　「帮我打开上周改过的那份方案。」豆豆先标出相似文件的日期和位置，等你确认再打开。
- **在陌生空间里带路**　转弯时，豆豆沿着可走的地面画出一小段路线，经过的箭头随之淡去。
- **一起看会儿灯**　你想聊时，豆豆把对话逐字放在视野的留白处，文字跟着它轻轻移动。你想安静时，它就静静待着。

![未来概念画面，豆豆在窗边夜景中问还想聊聊吗，还是咱们安静坐一会儿](images/companion.jpg)

[开发方向](ROADMAP.md) · [数据与权限](PRIVACY.md) · [体验授权与第三方声明](LICENSE.md) · [反馈问题](https://github.com/scilabcorr1-rgb/DotDot-Showcase/issues)

本仓库发布体验成品、介绍片和使用文档。请从上方链接或 Releases 下载。GitHub 自动生成的 Source code 只包含展示资料。
