# Operation Selection and Cross-Problem Transfer in Single-Step Applications of Physical Laws by Language Models

**语言模型单步应用物理规律时的运算选择与跨题迁移**

Tingyu Zhang and Yan Cen · Fudan University

[English manuscript (PDF)](main_en.pdf) · [中文论文（PDF）](main_zh.pdf) · [Reproducibility archive for v1.0.0 / 旧版复现包（ZIP）](https://github.com/emmm1e3m/PhysMech/releases/download/v1.0.0/source_and_figure_data.zip)

This study examines whether six language models can use the operation selected for one physics problem to compute a result from the values in another. We measure both shifts in operation selection preference and changes in complete numerical answers.

我们在六个语言模型上检验一道物理题中的运算线索能否用于另一题的数值，并分别考察运算选择偏好与完整数值答案的变化。

## Reproduce the tables and figures in v1.0.0 / 复现 v1.0.0 的表格与插图

Download the [release archive](https://github.com/emmm1e3m/PhysMech/releases/tag/v1.0.0) and extract it. From the extracted directory, run the following commands with Python 3.10 or later. They use saved model outputs and run on CPU.

下载并解压 [Release 中的复现包](https://github.com/emmm1e3m/PhysMech/releases/tag/v1.0.0)，在解压后的根目录使用 Python 3.10 或更高版本运行以下命令。利用已保存的模型输出即可在 CPU 上复现结果。

```sh
python -m pip install -r scripts/requirements-figures.txt
python scripts/reproduce_results.py
python scripts/reproduce_figures.py --reports-root reproduced/results
```

The archive's `README.md` maps each experiment to its data files. See `docs/data_guide.md` for record definitions and `docs/reproduce_inference.md` and `docs/reproduce_quadratic.md` for instructions on rerunning model inference.

复现包中的 `README.md` 列出论文各节对应的数据文件。`docs/data_guide.md` 解释各项记录，`docs/reproduce_inference.md` 和 `docs/reproduce_quadratic.md` 说明如何重新运行模型推理。
