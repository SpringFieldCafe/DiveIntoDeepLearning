# 实验二　多层感知机的简洁实现

[Notebook、运行输出与图表](../../notebooks/02-mlp-concise.ipynb)

## 方法

用 PyTorch 的 `nn.Sequential` 构建 `Flatten → Linear(784, 256) → 激活函数 → Linear(256, 10)`，在 Fashion-MNIST 上训练。基线使用批量大小 256、学习率 0.1、训练 10 轮。第一组对照替换激活函数，第二组固定 ReLU 后改变权重初始化方法。

## 结果

| 激活函数 | 测试准确率 |
| --- | ---: |
| ReLU | 83.40% |
| Sigmoid | 80.87% |
| Tanh | 82.71% |
| LeakyReLU | 83.40% |

| 权重初始化 | 测试准确率 |
| --- | ---: |
| Normal | 83.40% |
| Xavier | 84.38% |
| Kaiming | 84.37% |
| Orthogonal | 83.39% |

## 结论

本次运行中 ReLU 和 LeakyReLU 并列最高。Notebook 日志列出 ReLU，是因为取最大值时返回了第一个并列项。Xavier 和 Kaiming 相差 0.01 个百分点，需要重复实验才能判断这一差距是否稳定。
