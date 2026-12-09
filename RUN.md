\# 运行说明



\## 第 1 步：建环境

1\. 根据 `environment.yml` 创建 Conda 环境：

&#x20;  `conda env create -f environment.yml`

2\. 激活该环境：

&#x20;  `conda activate aieng`



\## 第 2 步：跑一条命令

运行训练脚本（以 seed=42 为例）：

`python scripts/hello\_ai.py --seed 42`



\## 第 3 步：看结果

运行结束后，产物会保存在 `outputs/run-<时间戳>/` 目录下。

你可以使用以下命令查看指标（Windows 环境使用 type 命令）：

`type outputs/run-<时间戳>/metrics.json`

期望看到的内容：包含 `"accuracy"` 字段，并且数值在 0.93-1.00 之间。

