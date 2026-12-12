# DiveIntoDeepLearning

《动手学深度学习》的课程学习与实验记录。Notebook 包含 PyTorch 实现、练习解答及已保存的 Matplotlib 图表。[School/src](School/src) 收录另外四份使用 MXNet 的章节练习脚本。

## 课程实验

| 实验 | Notebook | 报告 | 图表 |
| --- | --- | --- | ---: |
| 01 从零实现多层感知机 | [Notebook](notebooks/01-mlp-from-scratch.ipynb) | [报告](docs/labs/01-mlp-from-scratch.md) | 6 |
| 02 多层感知机的简洁实现 | [Notebook](notebooks/02-mlp-concise.ipynb) | [报告](docs/labs/02-mlp-concise.md) | 3 |
| 03 权重衰减 | [Notebook](notebooks/03-weight-decay.ipynb) | [报告](docs/labs/03-weight-decay.md) | 6 |
| 04 暂退法（Dropout） | [Notebook](notebooks/04-dropout.ipynb) | [报告](docs/labs/04-dropout.md) | 8 |
| 05 LeNet | [Notebook](notebooks/05-lenet.ipynb) | [报告](docs/labs/05-lenet.md) | 9 |
| 06 AlexNet | [Notebook](notebooks/06-alexnet.ipynb) | [报告](docs/labs/06-alexnet.md) | 17 |
| 07 VGG | [Notebook](notebooks/07-vgg.ipynb) | [报告](docs/labs/07-vgg.md) | 17 |
| 08 ResNet | [Notebook](notebooks/08-resnet.ipynb) | [报告](docs/labs/08-resnet.md) | 11 |
| 09 从零实现循环神经网络 | [Notebook](notebooks/09-rnn-from-scratch.ipynb) | [报告](docs/labs/09-rnn-from-scratch.md) | 23 |
| 10 序列到序列学习 | [Notebook](notebooks/10-seq2seq.ipynb) | [报告](docs/labs/10-seq2seq.md) | 19 |

[2026 年 9 月实验归档](docs/labs/september-2026.md)记录了恢复的练习提交和 Notebook 图表的生成日期。

## 查看与运行

可以直接打开 Notebook 查看保存的输出。重新训练时，从 `notebooks/` 打开文件，并选择装有实验依赖的 Python 内核。原运行环境为 Python 3.9、PyTorch 2.0.0（CUDA 11.8）、torchvision 0.15.1、d2l 0.17.6、NumPy 1.23.5 和 Matplotlib 3.7.2，也使用了 pandas 2.0.3、tqdm 和 IPython。部分对照实验使用 CUDA 和混合精度。首次运行会下载所需的公开数据。

## 分支与提交

- `HYZ` 用于日常开发。完成一项改动后，从 `HYZ` 向 `dev` 开 Pull Request。
- `dev` 用于集成和验证。确认 Notebook 输出或文档改动后，从 `dev` 向默认分支 `main` 开 Pull Request。
- `main` 保存可公开查看的稳定版本。合并时使用 merge commit 保留各项改动的提交记录。下一轮开发前，把 `dev` 的最新内容同步到 `HYZ`。
- 提交前查看暂存区差异，并检查 Notebook 的输出和元数据。公开内容使用示例值，排除姓名、学号、班级、个人邮箱、电脑路径和凭据。Git 提交使用 GitHub 用户名和 `noreply` 邮箱。

## 来源与许可

Notebook 在 Aston Zhang、Zachary C. Lipton、Mu Li 和 Alexander J. Smola 的[《动手学深度学习》中文第二版](https://zh.d2l.ai/)上补充了课程练习、图表和实验结果。每份 Notebook 开头链接到对应章节。教材派生文字按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 提供。教材构建配置列出了 CC BY-SA 4.0 和 MIT-0，中文源码仓库附有 Apache 2.0 许可。 [教材构建配置](https://github.com/d2l-ai/d2l-zh/blob/master/config.ini) · [中文源码许可](https://github.com/d2l-ai/d2l-zh/blob/master/LICENSE)

服饰样本来自 Zalando Research 的 [Fashion-MNIST（MIT）](https://github.com/zalandoresearch/fashion-mnist)。字符语言模型使用 [《时光机器》](https://www.gutenberg.org/ebooks/36)，翻译实验使用 [ManyThings 的英法平行语料](https://www.manythings.org/anki/)。
