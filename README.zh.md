# Jentzen 和 Riekert 猜想 3.13 的两种 Lean 证明

[English](README.md)

假设用十个隐藏单元可以让误差越来越接近其下确界，却没有任何十单元网络能达到这个值。加上第十一个单元，能把这个下确界再降低吗？在 [Jentzen 和 Riekert 的预印本 arXiv:2402.05155v1 第 15 页](https://arxiv.org/pdf/2402.05155v1#page=15) 所列的假设下，**只要下确界为正，就能降低**。

[推论 3.12](https://arxiv.org/pdf/2402.05155v1#page=15) 涵盖存在最优网络的情形。对只有一个隐藏层且激活函数具有判别性的网络，这两种证明去掉了存在最优网络的要求。结论涉及该架构的逼近能力，没有给出对所有目标都适用的最小改进幅度。

考虑宽度为 $h$、输出权重和偏置为实数的浅层网络。令 $I_h$ 表示平方损失在网络全部参数上的下确界。结论为

$$
I_h>0 \quad\Longrightarrow\quad I_{h+1}<I_h.
$$

即使能改进每一个网络，论证仍有缺口。沿着一列逼近下确界的网络，改进幅度可能趋于零。下面两种证明说明了为什么可以排除这种情况。

| 证明 | 阅读 | 核验 | 思路 |
|---|---|---|---|
| 重新缩放与正交性 | [三页 PDF](JR313.pdf) · [LaTeX](Note.tex) | [JR313.lean](JR313.lean) | 将整个输出连同偏置一起重新缩放。假设下确界不再下降，就能利用正交性推出与稠密性矛盾的结论。 |
| 有限平均 | [三页 PDF](OP1239Q1.pdf) · [LaTeX](OP1239Q1.tex) · [Markdown](OP1239Q1.md) | [OP1239Q1.lean](OP1239Q1.lean) | 选定一个表现更好的有限网络作为参照。它的每一项都能给出一种可行的扩展，只需增加一个单元。这些扩展的平均损失给出新下确界的上界。 |

**预印本更新。** 两篇论文现均使用 JMLR 官方预印本样式。定理、Lean 源码和适用范围未变。可从 LaTeX [复编两份 PDF](BUILD.md)。[Markdown](OP1239Q1.md) 和 [Typst](OP1239Q1.typ) 文件保留了早期的平均法短文。[v1.1.0 存档](https://github.com/Myles-AI-Research/jr313-lean/releases/tag/v1.1.0) 收录两篇论文的原版排版。本次更新没有改变提交给 OpenFrontiers 的内容。

<a id="scope-and-provenance"></a>

## 范围与来源

两种证明都**只处理问题 1**，即 [OpenFrontiers OP-1239](https://openfrontiers.vercel.app/problems/icm-2022-opt-26) 的第一问。它们讨论的是下确界意义下的最优误差，对随机梯度下降（SGD）、训练速度或问题 2 不作保证。

- **[v1.0.0](https://github.com/Myles-AI-Research/jr313-lean/releases/tag/v1.0.0)，2026 年 12 月 13 日。** 账号持有人的 AI 助手 Dot 自行选定了这个问题，并独立给出重新缩放的论证。账号持有人从 Dot 的消息中首次得知这项工作，随后请 Codex 检查。Codex 整理了短文并完成形式化。[原版 PDF](https://github.com/Myles-AI-Research/jr313-lean/blob/v1.0.0/JR313.pdf)、[LaTeX](https://github.com/Myles-AI-Research/jr313-lean/blob/v1.0.0/Note.tex)、Lean 源码和[核验日志](check.txt) 仍可从该版本及其源码存档获取。
- **[OpenFrontiers S-0001](https://openfrontiers.vercel.app/problems/icm-2022-opt-26#submission-6385e6b6-6e2b-4101-bded-be0fd1714b61)。** ChatGPT 和 Codex 参与了第二种论证、核验、撰文和形式化。平均法短文扩充了提交内容。[讨论区](https://openfrontiers.vercel.app/problems/icm-2022-opt-26#discussion) 链接了较早的证明。该提交被归为原问题的部分进展。

这里沿用 2024 年预印本的编号。[2025 年 3 月的手稿](https://zenodo.org/records/15101184) 中，推论 3.13 说的是另一个命题。期刊文章可通过 [DOI](https://doi.org/10.1137/24M1639464) 查找。

## Lean 核验了什么

> *I need someone to Lean on*

输入空间是实数轴上若干闭区间的笛卡尔积，配有有限 Borel 测度。目标函数有界且可测。激活函数可测、局部有界，并具有定义 3.7 所说的判别性。两个模块都将平方误差积分对网络参数取下确界的问题与 Hilbert 空间中的论证衔接起来。允许宽度为零，也允许输出权重为零。

| 声明 | 结论 |
|---|---|
| `JR313.conjecture_3_13_pos` | 风险下确界为正时，增加宽度会使其严格下降。 |
| `JR313.conjecture_3_13` | 在下确界首次为零的宽度之前，下确界严格下降。允许这一临界宽度为无穷大。 |
| `OP1239.question_one` | 在有限测度表述下，证明两个条件等价及下确界严格下降。 |
| `OP1239.conjecture_3_13` | 采用预印本的表述，从常值输出 0 和 1 的平方损失有限推出测度有限。 |

第一个模块用有限张成空间上的估计代替取极限的论证。第二个模块对线性张成空间作归纳，得到足以推出严格下降的二次估计。第二篇短文中的显式数值下界仅在文中证明，这里没有单独对应的 Lean 定理。

## 许可与署名

以下授权只涵盖本项目对自身贡献有权许可的部分。

| 材料 | 许可 |
|---|---|
| Lean 证明（`JR313.lean`、`OP1239Q1.lean`）和项目配置（`lakefile.toml`、`lean-toolchain`、`.gitattributes`、`.gitignore`） | [MIT](LICENSE)。再分发副本或实质部分时须保留版权及许可声明。 |
| 构建与 PDF 检查辅助文件（`build.py`、`check_pdf.py`、`requirements.txt`）以及空白 LaTeX 模板 | MIT。改编的辅助文件和起始模板须保留 [AI4Math 手稿排版贡献者声明](STYLE-LICENSE)。 |
| 本 README、[构建说明](BUILD.md) 和两篇短文中的原创文字及插图，包括源码和 PDF 版本（`Note.tex`、`JR313.pdf`、`OP1239Q1.tex`、`OP1239Q1.md`、`OP1239Q1.typ`、`OP1239Q1.pdf`） | [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)。 |

**两篇短文的建议署名。** *Two Lean proofs of Jentzen and Riekert’s Conjecture 3.13*，[jr313-lean](https://github.com/Myles-AI-Research/jr313-lean)，所用版本或提交，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。请链接至所用的具体短文或修订版本，并注明改动。

这些授权不改变原问题、所引出版物、OpenFrontiers 记录、第三方代码、依赖或嵌入字体的条款。请保留各自的署名和许可。[JMLR 官方样式](BUILD.md#official-style) 另行获取，保留上游声明。参见[范围与来源](#scope-and-provenance) 及下方参考文献。生成的依赖清单、校验和列表和核验日志中的工具输出均为记录，此处不另行授权。日志中复现的任何项目 Lean 源码仍采用 MIT 许可。

## 复现检查

项目固定使用 Lean 4.33.1 和 Mathlib 提交 `0df444a360eaa60ab8c11dca51a86af692955474`。安装 Lean 工具链管理器后，在仓库根目录运行以下命令。

```sh
lake exe cache get
lake build JR313 OP1239Q1
lake env leanchecker -v JR313 OP1239Q1
```

若要在重新构建前检查已发布的文件，请用 GNU coreutils 运行 `sha256sum -c SHA256SUMS`。PDF 构建与 Lean 核验相互独立。

[合并核验日志](check-both.txt) 记录了使用固定版本的预编译依赖进行的两次构建、各自的内核回放和一次联合导入。报告的公理为 `propext`、`Classical.choice` 和 `Quot.sound`。这些是本地检查，编辑审查和外部平台核验各自独立。[SHA256SUMS](SHA256SUMS) 列出除校验和列表自身以外所有受跟踪文件的哈希值。

## 相关工作

两种论证都使用了贪心逼近中的已有技巧，不主张优先权。

1. [Jentzen 和 Riekert](https://arxiv.org/abs/2402.05155v1)，设定 3.1、定义 3.7、命题 3.11、推论 3.12 和猜想 3.13。
2. [Borodin 和 Kopecká](https://arxiv.org/pdf/2108.04612#page=2)，*Sequences of m-term deviations in Hilbert space*，引言。
3. [Petrova](https://arxiv.org/pdf/1505.03604#page=4)，*Rescaled pure greedy algorithm for Hilbert and Banach spaces*，第 3 节。
4. [Dereventsov 和 Temlyakov](https://arxiv.org/pdf/1801.06198#page=25)，*A unified way of analyzing some greedy algorithms*，引理 10.2。第一篇短文解释了如何用该估计同样推出结论。
5. [Barron、Cohen、Dahmen 和 DeVore](https://arxiv.org/pdf/0803.1718#page=15)，*Approximation and learning by greedy algorithms*，定理 2.4 的证明，公式 (2.43)–(2.45)。
