---
base_model: Qwen/Qwen3.5-4B
base_model_relation: finetune
datasets:
  - ise-uiuc/Magicoder-OSS-Instruct-75K
language:
  - zh
  - en
license: apache-2.0
tags:
  - gguf
  - qwen
  - qwen3.5
  - code
  - unsloth
  - lora
pipeline_tag: text-generation
---

# Qwen3.5-4B 写代码助手（GGUF）

基于 `unsloth/Qwen3.5-4B` 用 Unsloth 16-bit LoRA 微调的代码助手，导出为 GGUF q4_k_m（约 2.6GB），可在 Ollama / LM Studio 本地运行。

## 训练信息

- **基座模型**：`unsloth/Qwen3.5-4B`（上游 `Qwen/Qwen3.5-4B`，Apache 2.0）
- **数据**：`ise-uiuc/Magicoder-OSS-Instruct-75K`（MIT）随机 3000 条 + 12 条原创中文代码问答种子（重复 8 遍），合计 3096 条，ChatML 格式化，只对回答计算 loss
- **方法**：Unsloth 16-bit LoRA r=16（官方不推荐 Qwen3.5 用 4-bit QLoRA），seq 2048，batch 2×grad accum 4，lr 2e-4 余弦，1 epoch 387 步
- **硬件**：Google Colab 免费 Tesla T4，训练 80.0 分钟，峰值显存 11.03GB
- **结果**：loss 步 10 = 0.454703 → 步 380 = 0.267270（最后记录）；GGUF q4_k_m 文件 `Qwen3.5-4B.Q4_K_M.gguf`，2.622GB，纯文本（mmproj 导出失败，不影响文本使用）；4 题中文代码审查回答均正确
- **代码与复现**：[GitHub 仓库（含 Colab 训练笔记本）](https://github.com/19911372331/-qwen3.5-4b-coder)

## 使用方法

### Ollama（一条命令）

```bash
ollama run hf.co/qwen-ysbia/qwen3.5-4b-coder-gguf
```

Ollama 会直接从 Hugging Face 拉取 Q4_K_M GGUF 并运行，无需先下载。

### Ollama（本地文件 + 中文系统提示）

下载 `Qwen3.5-4B.Q4_K_M.gguf` 后，在同目录建 `Modelfile`：

```
FROM ./Qwen3.5-4B.Q4_K_M.gguf
SYSTEM "你是一个写代码助手，用中文回答，代码给出完整可运行示例。"
```

然后：

```bash
ollama create qwen35-coder -f Modelfile
ollama run qwen35-coder
```

### LM Studio

直接在本页下载 `.gguf` 文件，或在 LM Studio 内搜索本模型加载。

## 许可证

- 基座模型 `Qwen/Qwen3.5-4B`：Apache License 2.0
- 训练数据集 `ise-uiuc/Magicoder-OSS-Instruct-75K`：MIT
- 本模型按 Apache 2.0 发布；与 Alibaba Cloud / Qwen Team 无隶属或背书关系。

## 局限

- 英文数据为主，中文靠系统提示+种子，建议提问时强调「用中文回答」
- 轻量微调（1 epoch / 约 3000 条），学习实验用途，非生产级
- 只微调语言层，视觉层未动
