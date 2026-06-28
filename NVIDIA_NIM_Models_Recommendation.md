# NVIDIA NIM 模型推荐表 - AI 编程助手对比

> 生成日期: 2026-06-28
> 数据来源: https://build.nvidia.com/models?filters=nimType%3Anim_type_preview

---

## 📊 完整对比总表

| AI助手 | 级别 | 推荐模型 | 提供商 | 主要优势 | 30天API用量 | Free Endpoint |
|--------|------|---------|--------|----------|-------------|---------------|
| **Claude Code** | 🥇 Opus级 | 
emotron-3-super-120b-a12b | NVIDIA | 代理推理+工具调用+1M上下文+编码全能 | 60M+ | ✅ |
| | | glm-5.1 | 智谱AI | 旗舰代理工作流+长程推理 | 28M | ✅ |
| | 🥈 Sonnet级 | deepseek-v4-flash | DeepSeek AI | 284B MoE优化快速编码+1M上下文 | 15M | ✅ |
| | | minimax-m2.7 | MiniMax | 230B Dense专注编码/推理/办公 | 14M | ✅ |
| | 🥉 Haiku级 | qwen3.5-122b-a10b | Qwen | 122B MoE(10B激活)+高效+Agent就绪 | 10M | ✅ |
| **Codex** | 主力 | 
emotron-3-super-120b-a12b | NVIDIA | 代理推理+工具调用+1M上下文 | 60M+ | ✅ |
| | 备选 | glm-5.1 | 智谱AI | 旗舰代理工作流+长程推理 | 28M | ✅ |
| | 速度 | deepseek-v4-flash | DeepSeek AI | 快速MoE+编码优化 | 15M | ✅ |
| **Hermes** | 通用 | glm-5.1 | 智谱AI | Agentic工作流+多模态理解 | 28M | ✅ |
| | 视觉 | cosmos3-nano-reasoner | NVIDIA | 视觉理解专用 | 2K | ✅ |
| | 效率 | qwen3.5-122b-a10b | Qwen | 10B激活极低延迟 | 10M | ✅ |

---

## 🎯 Claude Code 专用对比表

| Claude级别 | 对标NVIDIA模型 | 提供商 | 核心能力 | 最佳场景 |
|------------|---------------|--------|----------|----------|
| **Opus** | 
emotron-3-super-120b-a12b | NVIDIA | 代理推理+1M上下文+工具调用+编码 | 复杂重构、理解整个代码库 |
| **Opus** | glm-5.1 | 智谱AI | Agentic工作流+长程推理+中文优秀 | 多步骤代理任务 |
| **Sonnet** | deepseek-v4-flash | DeepSeek AI | 快速编码+1M上下文+MoE高效 | 日常代码补全生成 |
| **Sonnet** | minimax-m2.7 | MiniMax | 230B编码专精+Dense低延迟 | 代码审查补全 |
| **Haiku** | qwen3.5-122b-a10b | Qwen | 122B MoE 10B激活+成本极低 | 快速简单补全 |
| **Haiku** | mistral-small-4-119b-2603 | Mistral AI | 256k上下文+混合MoE | 中等复杂度任务 |

---

## 🔧 Codex 专用对比表

| 任务类型 | 推荐模型 | 提供商 | 核心优势 | 30天用量 |
|---------|---------|--------|----------|----------|
| **复杂推理** | 
emotron-3-super-120b-a12b | NVIDIA | 代理推理+工具调用+1M上下文 | 60M+ |
| **日常编码** | deepseek-v4-flash | DeepSeek AI | 速度快+成本低+编码优化 | 15M |
| **视觉任务** | cosmos3-nano-reasoner | NVIDIA | 视觉理解专用 | 2K |
| **长文档** | glm-5.1 | 智谱AI | 1M上下文+代理工作流 | 28M |
| **快速补全** | qwen3.5-122b-a10b | Qwen | 10B激活极快响应 | 10M |

---

## 🐝 Hermes 专用对比表

| 任务场景 | 推荐模型 | 提供商 | 核心优势 | 30天用量 |
|---------|---------|--------|----------|----------|
| **通用助手** | glm-5.1 | 智谱AI | Agentic工作流+长程推理 | 28M |
| **视觉理解** | cosmos3-nano-reasoner | NVIDIA | 视觉推理专用 | 2K |
| **效率优先** | qwen3.5-122b-a10b | Qwen | 10B激活参数极低延迟 | 10M |
| **复杂推理** | 
emotron-3-super-120b-a12b | NVIDIA | 代理推理+工具调用 | 60M+ |

---

## 📋 按任务类型筛选

| 任务类型 | 首选模型 | 备选模型 | 提供商 |
|---------|---------|---------|--------|
| **视觉理解** | cosmos3-nano-reasoner | kimi-k2.6 | NVIDIA / Moonshot |
| **网页提取** | 
emotron-3-super-120b-a12b | qwen3.5-122b-a10b | NVIDIA / Qwen |
| **压缩/效率** | deepseek-v4-flash | qwen3.5-122b-a10b | DeepSeek / Qwen |
| **技能中心** | 
emotron-3-super-120b-a12b | glm-5.1 | NVIDIA / 智谱AI |
| **审批/安全** | 
emotron-3.5-content-safety | - | NVIDIA |
| **MCP集成** | glm-5.1 | 
emotron-3-super-120b-a12b | 智谱AI / NVIDIA |
| **标题生成** | minimax-m3 | glm-5.1 | MiniMax / 智谱AI |
| **代码维护** | deepseek-v4-pro | deepseek-v4-flash | DeepSeek AI |

---

## 💡 模型详情

### 🥇 nemotron-3-super-120b-a12b (NVIDIA)
- **URL**: https://build.nvidia.com/nvidia/nemotron-3-super-120b-a12b
- **描述**: Open, efficient hybrid Mamba-Transformer MoE with 1M context, excelling in agentic reasoning, coding, planning, tool calling, and more
- **核心优势**: 代理推理 + 工具调用 + 1M上下文 + 编码全能
- **API调用量**: 60M+ (最高)
- **Free Endpoint**: ✅

### 🥈 glm-5.1 (智谱AI)
- **URL**: https://build.nvidia.com/z-ai/glm-5.1
- **描述**: GLM-5.1 is a flagship LLM for agentic workflows, coding, and long-horizon reasoning tasks
- **核心优势**: Agentic工作流 + 长程推理 + 中文支持优秀
- **API调用量**: 28M
- **Free Endpoint**: ✅

### 🥉 deepseek-v4-flash (DeepSeek AI)
- **URL**: https://build.nvidia.com/deepseek-ai/deepseek-v4-flash
- **描述**: DeepSeek V4 Flash is a 284B MoE model with 1M-token context optimized for fast coding and agents
- **核心优势**: 速度优化 + MoE高效 + 编码专用
- **API调用量**: 15M
- **Free Endpoint**: ✅

### minimax-m2.7 (MiniMax)
- **URL**: https://build.nvidia.com/minimaxai/minimax-m2.7
- **描述**: MiniMax M2.7 is a 230B-parameter text-to-text AI model excelling in coding, reasoning, and office tasks
- **核心优势**: 编码专精 + Dense低延迟 + 办公任务
- **API调用量**: 14M
- **Free Endpoint**: ✅

### qwen3.5-122b-a10b (Qwen)
- **URL**: https://build.nvidia.com/qwen/qwen3.5-122b-a10b
- **描述**: 122B MoE LLM (10B active) for coding, reasoning, multimodal chat. Agent-ready
- **核心优势**: 10B激活极低延迟 + 成本效益极高 + Agent就绪
- **API调用量**: 10M
- **Free Endpoint**: ✅

### cosmos3-nano-reasoner (NVIDIA)
- **URL**: https://build.nvidia.com/nvidia/cosmos3-nano-reasoner
- **描述**: Vision language model that excels in understanding the physical world using structured reasoning on videos or images
- **核心优势**: 视觉理解专用 + 结构化推理
- **API调用量**: 2K
- **Free Endpoint**: ✅

### deepseek-v4-pro (DeepSeek AI)
- **URL**: https://build.nvidia.com/deepseek-ai/deepseek-v4-pro
- **描述**: DeepSeek V4 scales to 1M-token context windows with efficient MoE architecture for coding tasks
- **核心优势**: 1M上下文 + 代码维护专用
- **API调用量**: 8M
- **Free Endpoint**: ✅

### kimi-k2.6 (Moonshot)
- **URL**: https://build.nvidia.com/moonshotai/kimi-k2.6
- **描述**: 1T multimodal MoE for long-horizon coding, agentic tool use, and image/video understanding
- **核心优势**: 1T MoE + 多模态支持 + 工具使用
- **API调用量**: 7M
- **Free Endpoint**: ✅

### nemotron-3.5-content-safety (NVIDIA)
- **URL**: https://build.nvidia.com/nvidia/nemotron-3.5-content-safety
- **描述**: Multilingual, multimodal model for detecting unsafe and toxic content
- **核心优势**: 内容安全审核专用
- **API调用量**: 1M
- **Free Endpoint**: ✅

---

## 🚀 选择建议

| 需求场景 | 推荐模型 | 原因 |
|---------|---------|------|
| 追求最高性能 | 
emotron-3-super-120b-a12b | 60M+ API调用验证，代理能力最强 |
| 追求性价比 | deepseek-v4-flash | 15M API调用，速度快成本低 |
| 追求低延迟 | qwen3.5-122b-a10b | 10B激活参数，极快响应 |
| 中文为主 | glm-5.1 | 智谱AI中文支持最佳 |
| 视觉任务 | cosmos3-nano-reasoner | NVIDIA视觉专用模型 |
| 复杂推理 | 
emotron-3-super-120b-a12b | 代理推理+工具调用 |
| 日常编码 | deepseek-v4-flash | 编码优化+速度快 |

---

## 📌 快速访问链接

所有模型均支持 **Free Endpoint** 可在 https://build.nvidia.com 免费测试。

- [nemotron-3-super-120b-a12b](https://build.nvidia.com/nvidia/nemotron-3-super-120b-a12b)
- [glm-5.1](https://build.nvidia.com/z-ai/glm-5.1)
- [deepseek-v4-flash](https://build.nvidia.com/deepseek-ai/deepseek-v4-flash)
- [minimax-m2.7](https://build.nvidia.com/minimaxai/minimax-m2.7)
- [qwen3.5-122b-a10b](https://build.nvidia.com/qwen/qwen3.5-122b-a10b)
- [cosmos3-nano-reasoner](https://build.nvidia.com/nvidia/cosmos3-nano-reasoner)
- [deepseek-v4-pro](https://build.nvidia.com/deepseek-ai/deepseek-v4-pro)
- [kimi-k2.6](https://build.nvidia.com/moonshotai/kimi-k2.6)
- [nemotron-3.5-content-safety](https://build.nvidia.com/nvidia/nemotron-3.5-content-safety)

---

*本文档由 Codex AI 辅助生成，数据来源于 NVIDIA Build 官方网站*
