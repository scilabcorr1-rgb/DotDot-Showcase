# 体验版使用说明与第三方声明

豆豆 DotDot 原创程序和演示内容 © scilabcorr1-rgb。允许下载体验版用于个人非商业试用、学习与评估。欢迎分享本项目的 GitHub 页面链接。原创部分未授予商业使用、重新打包分发或再许可权限。如需合作，请通过仓库 Issues 联系。实验功能可能出现误判，请勿将其用于实际出行导航或其他安全关键决策。

第三方组件按各自的许可条款提供，上述使用范围不限制其原有授权。

| 组件 | 用途与来源 | 随附声明 |
| --- | --- | --- |
| [Three.js 0.188.0](https://github.com/mrdoob/three.js) | 三维渲染及附加几何工具 | [MIT](licenses/three.txt) |
| [three-mesh-bvh 0.10.1](https://github.com/gkjohnson/three-mesh-bvh) | 空间射线检测 | [MIT](licenses/three-mesh-bvh.txt) |
| [MediaPipe Tasks Vision 0.10.35](https://github.com/google-ai-edge/mediapipe) | 手部识别运行时及 WebAssembly 文件 | [Apache 2.0](licenses/Apache-2.0.txt) |
| [Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) | 手部关键点模型，[发布文件](https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task) | 参见模型发布说明及随附 Apache 2.0 文本 |

桌面体验包内的 MediaPipe 许可文本位于 `prototype/public/hand/LICENSE-2.0.txt`，手机端位于 APK 的 `assets/hand/LICENSE-2.0.txt`。

可选视觉安装脚本另行下载 [llama.cpp](https://github.com/ggml-org/llama.cpp) 及 [SmolVLM-256M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-256M-Instruct) 的 [GGUF 文件](https://huggingface.co/ggml-org/SmolVLM-256M-Instruct-GGUF)。这些下载内容适用各自的许可与使用说明。
