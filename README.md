# LLM Fine-tuning vs LoRA 对比课程

本项目旨在深入对比分析大语言模型（LLM）的两种主要微调方法：
- **全量微调（Full Fine-tuning）**
- **LoRA（Low-Rank Adaptation）**

## 项目结构

```
llm_course/
├── README.md                          # 项目说明
├── docs/
│   └── finetune_vs_lora_comparison.md # 详细对比文档
└── examples/                          # 代码示例（待添加）
```

## 快速导航

- [全量微调 vs LoRA 详细对比](./docs/finetune_vs_lora_comparison.md)

## 主要内容

1. **原理对比**：深入理解两种方法的技术原理
2. **优缺点分析**：全面分析各自的优势和局限性
3. **使用场景**：帮助你选择最适合的微调方法
4. **性能对比**：内存、速度、效果等多维度对比
5. **实践建议**：何时选择哪种方法

## 快速概览

| 特性 | 全量微调 | LoRA |
|------|---------|------|
| 参数更新量 | 100% | <1% |
| 内存需求 | 非常高 | 低 |
| 训练速度 | 慢 | 快 |
| 适用模型大小 | 小到中型 | 任意大小 |
| 效果 | 最优 | 接近全量微调 |
| 部署灵活性 | 低 | 高 |

## 开始学习

阅读详细文档：[全量微调 vs LoRA 完整对比](./docs/finetune_vs_lora_comparison.md)

## 贡献

欢迎提交问题和改进建议！
