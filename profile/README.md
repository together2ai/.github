[![together2ai — Explore AI systems through short articles and reproducible experiments, from GPU memory access to LLM inference.](./assets/home-en.webp)](https://together2ai.com/?lang=en#home)

<p align="center"><a href="#zh">简体中文</a> · <a href="#en">English</a></p>

<a id="zh"></a>
## AI 同路人

从 GPU 访存到大模型推理，我们用短文章和可复现实验读懂 AI 系统。

**从一个 Warp 开始。** 让 32 个线程分别沿行、沿列读取矩阵。每个线程都只读一个数，为什么访存效率会不同？[跟着文章算一遍地址 →](https://together2ai.com/articles/warp)

| 想做什么 | 从这里开始 |
| --- | --- |
| 动手写第一个 CUDA 程序 | [hello-cuda](https://github.com/together2ai/hello-cuda) · 从向量加法开始练习 |
| 画出推理流程，保留公式和推导 | [砚图 YanSketch](https://github.com/together2ai/yan-sketch) · 在本地白板上画图、编辑 LaTeX |
| 分析模型推理延迟 | [大模型推理系统](https://together2ai.com/series/llm) · 区分首字等待时间和后续生成速度 |

[全部专题](https://together2ai.com/?lang=zh#blog) · [文章归档](https://together2ai.com/?lang=zh#archive) · [在留言板提问](https://together2ai.com/?lang=zh#board)

发现了问题？欢迎在对应仓库提交 Issue，附上复现步骤、运行环境和实际结果。

---

<a id="en"></a>
## together2ai

We explore AI systems through short articles and reproducible experiments, from GPU memory access to LLM inference.

**Start with one warp.** Have 32 threads read a matrix by row, then by column. Each thread reads just one number. Why does memory access efficiency change? [Work through the addresses →](https://together2ai.com/en/articles/warp)

| What would you like to do? | Start here |
| --- | --- |
| Write your first CUDA program | [hello-cuda](https://github.com/together2ai/hello-cuda) · Start with vector addition |
| Sketch an inference pipeline and keep the math editable | [YanSketch](https://github.com/together2ai/yan-sketch) · Draw diagrams and edit LaTeX on a local whiteboard |
| Investigate inference latency | [How LLM inference works](https://together2ai.com/en/series/llm) · Separate time to first token from generation speed |

[All series](https://together2ai.com/?lang=en#blog) · [Articles](https://together2ai.com/?lang=en#archive) · [Ask a question](https://together2ai.com/?lang=en#board)

Found a bug? Open an issue in the relevant repository with steps to reproduce it, your environment and the result you saw.
