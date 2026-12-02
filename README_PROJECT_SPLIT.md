## 部署版项目说明

这个目录用于单独做开发板部署、轻量化和推理链路改造。

建议用途：
- 新增 Jetson / 边缘部署脚本
- 替换更小权重或部署配置
- 做 TensorRT、FP16、ROI-only 等部署优化

说明：
- 该目录由 `d:\zjy\code\RealtimeAI-Inspect` 复制生成
- 原始论文主线代码请继续保留在 `d:\zjy\code\RealtimeAI-Inspect-original`
- 部署相关改动尽量只放在这个目录，避免覆盖原始版实现
