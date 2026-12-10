# 烟火与盗伐模型验证

森林烟火双类检测浏览器端推理 + 三个开源模型本机实测结果页（2026-12-10，CPU 实测）。

- 页面：`index.html`（GitHub Pages 静态托管）
- 浏览器推理：Oralmanke/fire-detection YOLO11s，`assets/fire_dynamic_fp16.onnx`（19.2 MB，由 best.pt 导出：dynamic、opset 12、FP16；预处理 rect stride-32 letterbox，输出 [1,6,N]，类别 smoke/fire）。图片只在访问者浏览器本地处理。
- 预跑结果：`assets/results.json`（Oralmanke、MegaDetector V6 MDV6-yolov9-c、DeepForest，8 条记录）。

## 许可证与来源
- Oralmanke/fire-detection 仓库 MIT；YOLO11 权重 AGPL-3.0，商用闭源需注意。
- MegaDetector MDV6-yolov9-c：MIT。DeepForest：MIT。
- 测试图为 Wikimedia Commons 公开图片与 DeepForest 自带样例，逐图来源见 results.json 与原测试报告。
