# IPv6 DDoS Defense: TFL-LSTM & Dataset Builder

[中文版本](#中文) | [English Version](#english)

---

## 中文

本项目为针对 IPv6 拒绝服务攻击（DDoS）的防御系统研究，致力于在轻量化与实时性约束下实现高吞吐的网络流入侵检测。项目核心内容包含两个主要部分：**多源融合的包级特征数据集** 的构建与清洗，以及轻量化 **TFL-LSTM** 模型的结构设计与量化部署。

### 1. 多源融合的包级特征数据集构建 (Dataset Builder)
针对现有 IPv6 公开数据集匮乏、特征维度不全的问题，本项目提供了一套完整的包级特征提取体系。这部分需要用户在 `Dataset_Builder/Pcaps/` 目录下提供原始的数据流抓包文件（PCAP）。考虑到数据隐私与文件体量限制，我们未提供全部原始抓包，但开源了相关的构建脚本。

> **注：** 本项目已提供构建完毕的参考数据集（位于 `Dataset/combined_ipv6_balanced_dataset.csv`），可以直接用于模型的全流程训练验证。

### 2. TFL-LSTM 模型的构建与训练 (TFL-LSTM)
在所构建数据集的基础上，进行 TFL-LSTM 轻量级异常检测模型的训练与指标验证。模型设计结合了基于重要性评分（ExtraTrees）的特征精简、自适应网络结构化剪枝，以及 TFLite Int8 全整型量化技术。

**快速开始建议**：
对于仅关注模型性能、部署与验证的用户，鉴于原始 PCAP 的构建耗时，**我们建议跳过数据集的构建阶段，直接运行** `TFL-LSTM/4_TFL_LSTM.ipynb`。该脚本直接读取预置的多源融合数据集，涵盖特征工程、剪枝模型训练与量化导出全流程，并展示对比实验性能。

### 运行环境
执行实验评估需符合给定的软硬件环境，主要的依赖项记录于 `requirements.txt`。执行前可配置对应的 Conda 或 Python 虚拟环境：

```bash
conda create -n d2l_tf python=3.9
conda activate d2l_tf
pip install -r requirements.txt
```

---

## English

This project focuses on building an efficient DDoS defense system for IPv6 networks, with an emphasis on lightweight processing and real-time inference constraints. The core scope of the repository consists of two distinct components: the construction of a **multi-source fused packet-level feature dataset**, and the training workflow of the lightweight **TFL-LSTM** architecture.

### 1. Multi-source Fused Dataset Construction (Dataset Builder)
To address the lack of diverse, high-quality IPv6 intrusion datasets, this repository provides a complete pipeline to process raw traffic captures. This section requires the user to supply their own raw packet capture files (PCAPs) under the `Dataset_Builder/Pcaps/` directory.

> **Note:** A complete, pre-built reference dataset (`Dataset/combined_ipv6_balanced_dataset.csv`) is included within this repository, which is sufficient for reproducing model training and offline validation.

### 2. TFL-LSTM Model Construction & Training (TFL-LSTM)
Using the constructed dataset, the framework trains and validates the TFL-LSTM intrusion detection model. The modeling process leverages feature selection mechanisms (ExtraTrees), structural network pruning constraints, and TFLite full integer (Int8) quantization techniques to optimize deployability.

**Quick Start Recommendation:**
Because generating packet-level features from raw PCAPs can be time-consuming, **we highly recommend directly running** `TFL-LSTM/4_TFL_LSTM.ipynb`. This notebook processes the pre-compiled fused dataset to complete the entire pipeline: from feature engineering and pruned model training, down to Int8 quantization and runtime artifact derivation.

### Environment Setup
All major software dependencies required to reproduce the environment have been documented in `requirements.txt`. It is recommended to use an isolated conda environment for testing:

```bash
conda create -n d2l_tf python=3.9
conda activate d2l_tf
pip install -r requirements.txt
```