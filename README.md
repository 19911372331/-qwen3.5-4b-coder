# Qwen3.5-4B 写代码助手（Unsloth 微调）

基于 `unsloth/Qwen3.5-4B` 微调的代码助手模型，导出为 GGUF 格式，可在 Ollama / LM Studio 本地运行。

> 📦 **模型下载（Hugging Face）**：https://huggingface.co/qwen-ysbia/qwen3.5-4b-coder-gguf

## 模型简介

- **基座模型**：`unsloth/Qwen3.5-4B`（上游 `Qwen/Qwen3.5-4B`，Qwen Team / Alibaba Cloud）
- **微调方式**：Unsloth 16-bit LoRA（r=16）。注：官方不推荐对 Qwen3.5 做 4-bit QLoRA（量化差异高于正常水平），故使用 16-bit LoRA
- **训练硬件**：Google Colab 免费 Tesla T4（15GB 显存，加载后占用 8.63GB，训练峰值 11.03GB）
- **导出格式**：GGUF q4_k_m，文件 `Qwen3.5-4B.Q4_K_M.gguf`，2.622GB。视觉投影 mmproj 导出失败（`KeyError: 'image_mean'`），本发布为纯文本 GGUF，可用于 llama.cpp / Ollama
- **训练数据**：
  - [`ise-uiuc/Magicoder-OSS-Instruct-75K`](https://huggingface.co/datasets/ise-uiuc/Magicoder-OSS-Instruct-75K)（MIT 许可证）随机取 3000 条，过滤问题+答案 >6000 字符的样本
  - 内置 12 条原创中文代码问答种子，重复 8 遍（96 条）+ 中文系统提示
  - 合计 3096 条，ChatML 格式化，`train_on_responses_only` 只对回答计算 loss

## 训练参数

| 参数 | 值 |
|---|---|
| max_seq_length | 2048 |
| LoRA r / alpha | 16 / 16 |
| batch × grad accum | 2 × 4（等效 8） |
| 学习率 | 2e-4（余弦衰减，warmup 10 步） |
| 优化器 | adamw_8bit |
| epoch | 1（约 387 步） |
| 精度 | fp16（T4 不支持 bf16） |
| 框架版本 | transformers 5.5.0（固定）、numpy<2.3、Unsloth |

实际训练（2026-12-21）：387/387 步、1 epoch、耗时 80.0 分钟。loss：步 10 = 0.454703，步 100 = 0.271223，步 200 = 0.318438，步 300 = 0.245916，步 380 = 0.267270（最后记录，387 步无单独日志），全程约 0.24–0.33 波动、未 NaN。

审查测试（4 题，中文回答，代码均正确）：

1. 列表出现次数最多元素：用 `Counter.most_common`，示例输出 3、出现 3 次，正确；小瑕疵是写成脚本片段而非函数定义。
2. JavaScript 嵌套数组拍平：递归实现正确，示例输出 `[1,2,3,4,5]`。
3. 可变默认参数 `lst=[]` bug 修复：正确指出默认参数只评估一次、被所有调用共享，改用 `None`；解释中「闭包污染」说法不准确。
4. 两数之和 O(n)：哈希表一次遍历，示例 `twoSum([2,7,11,15],9)` 输出 `[0,1]`，复杂度说明正确。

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

在 LM Studio 中搜索/下载 Hugging Face 上的 GGUF 文件，或将下载的 `.gguf` 文件放入模型目录后加载即可。

## 复现训练

打开 [`train-qwen35-4b-coder.ipynb`](train-qwen35-4b-coder.ipynb)，在 Colab 选择 T4 GPU 运行时，从上到下运行即可。总时长约 1.5–2 小时（下模型约 9GB + 训练 40–70 分钟 + GGUF 导出 10–20 分钟）。

注意：免费 Colab 闲置会断开，LoRA/GGUF 产物请及时下载或保存到 Google Drive。

## 许可证

- **基座模型** `Qwen/Qwen3.5-4B`：**Apache License 2.0**（经 Hugging Face 模型页及多个衍生仓库核实，2026-12-21）
- **训练数据集** `ise-uiuc/Magicoder-OSS-Instruct-75K`：**MIT 许可证**
- **本仓库代码/笔记本**：Apache License 2.0（见 [LICENSE](LICENSE)）
- 本模型为基座模型的微调衍生作品，按 Apache 2.0 发布；与 Alibaba Cloud / Qwen Team 无隶属或背书关系。

## 局限

- 训练数据以英文为主，中文回答靠系统提示+中文种子，效果有限；中文提问时建议强调「用中文回答」
- 仅 1 epoch、约 3000 条数据的轻量微调，定位是学习/实验用途，非生产级模型
- 只微调了语言层，视觉层未动
