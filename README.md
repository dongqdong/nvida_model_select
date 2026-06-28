<!-- PROJECT BADGES -->
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-blue.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Last Updated](https://img.shields.io/badge/last%20updated-2026--06--28-green.svg)

# NVIDIA NIM 模型推荐表

> 基于 NVIDIA NIM (NVIDIA Inference Microservices) 的 AI 编程助手模型对比与推荐

[快速开始](#快速开始) · [模型对比](#完整对比总表) · [按任务筛选](#按任务类型筛选) · [贡献指南](CONTRIBUTING.md)

## 快速开始

| 需求场景 | 推荐模型 | 特点 |
|---------|---------|------|
| 最高性能 | [nemotron-3-super-120b-a12b](https://build.nvidia.com/nvidia/nemotron-3-super-120b-a12b) | 代理推理 + 1M 上下文 |
| 性价比 | [deepseek-v4-flash](https://build.nvidia.com/deepseek-ai/deepseek-v4-flash) | 快速 + 低成本 |
| 低延迟 | [qwen3.5-122b-a10b](https://build.nvidia.com/qwen/qwen3.5-122b-a10b) | 10B 激活参数 |
| 中文优先 | [glm-5.1](https://build.nvidia.com/z-ai/glm-5.1) | 智谱 AI 中文优化 |

所有模型均支持 **Free Endpoint**，可在 [NVIDIA Build](https://build.nvidia.com) 免费测试。

## 目录结构

```
.
|-- README.md                                    # 项目说明
|-- NVIDIA_NIM_Models_Recommendation.md          # 模型推荐详情
|-- LICENSE                                      # CC0 许可证
|-- CONTRIBUTING.md                              # 贡献指南
|-- CHANGELOG.md                                 # 更新日志
|-- .gitignore
|-- .github/
|   |-- ISSUE_TEMPLATE/                          # Issue 模板
|   |-- PULL_REQUEST_TEMPLATE.md                 # PR 模板
|   -- workflows/docs.yml                        # CI 工作流
```

## 文件说明

- `NVIDIA_NIM_Models_Recommendation.md`：详细的模型对比表格，包含以下内容：
  - **完整对比总表**：列出各大模型在不同维度的对比
  - **专用对比表**：分别针对 Claude Code、Codex、Hermes 等不同助手的推荐模型
  - **按任务类型筛选**：根据视觉理解、网页提取、压缩/效率等场景给出推荐
  - **模型详情**：每款模型的官方链接、描述、核心优势等
  - **选择建议**：根据不同需求给出推荐模型及理由

## 使用方法

1. 打开 `NVIDIA_NIM_Models_Recommendation.md` 文件
2. 根据使用场景查阅对应的推荐模型
3. 点击模型链接跳转到 NVIDIA Build 页面获取更多信息

## 贡献指南

欢迎提交 Pull Request 或 Issue 来完善此文档。详情请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

本项目采用 CC0 1.0 通用公共领域 dedication，可自由使用、修改和分发。详见 [LICENSE](LICENSE) 文件。

---

*本文档由 Codex AI 辅助生成，数据来源于 NVIDIA Build 官方网站。*
