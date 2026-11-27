# Vendi Score MCP — 经过实测验证的 CPU 版科研工具

[English](README.md) | **简体中文**

[![Release](https://img.shields.io/github/v/release/Liuenzecs/vendi-score-mcp)](https://github.com/Liuenzecs/vendi-score-mcp/releases/latest)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Runtime: CPU-Only](https://img.shields.io/badge/Runtime-CPU--Only-lightgrey.svg)](#范围与已知限制)
[![MCP](https://img.shields.io/badge/Protocol-MCP-informational.svg)](https://modelcontextprotocol.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

将公开 AI/机器学习论文的数值核心封装为可调用的 **MCP（Model Context Protocol）** 工具：获取官方代码 → 直接测试原函数 → 薄类型封装 → 真实 stdio 调用 → 独立解压安装验收。

本仓库提供面向官方 **Vendi Score** 实现的纯 CPU 版 MCP 适配器，包含两个核心工具，可直接根据输入的相似度核矩阵或数值向量计算多样性指标，**无需本地模型、GPU、向量提取或任何 API 密钥**。

- **原始论文**：[Cousins Of The Vendi Score: A Family Of Similarity-Based Diversity Metrics For Science And Machine Learning](https://proceedings.mlr.press/v238/pasarkar24a.html)（AISTATS 2024）。*注：本仓库为 2026 年独立工程复现与封装验证示例，并非声明论文发表于 2026 年。*
- **官方代码**：[vertaix/Vendi-Score](https://github.com/vertaix/Vendi-Score)，源码锁定至 commit `ff1dfdbe6356b98a6087540f215b9a9db6db7c11`。

## 可复现验证流水线

```mermaid
flowchart LR
    Up["锁定官方源码\n(vertaix/Vendi-Score)"] --> Native["原函数基准测试\n(reference.json)"]
    Up --> Adapter["薄类型 MCP 适配器\n(算法核心零改动)"]
    Adapter --> Stdio["真实 Stdio MCP 调用\n与独立 ZIP 解压验收"]
    Native --> Diff["零数值偏差核验\n(最大误差 = 0，81 项测试)"]
    Stdio --> Diff
    Diff --> Prov["可追溯证据归档\n(reports/*.json)"]
```

## 安装与连接

已在 **Windows x64 / Python 3.11** 环境下完成实测。可从 [Releases](https://github.com/Liuenzecs/vendi-score-mcp/releases) 下载 `Vendi-Score-mcp.zip` 解压，并按 [USAGE.md](USAGE.md) 配置使用。首次安装依赖需联网，实际数值计算完全离线、无需任何 API。

若从源码运行，在仓库根目录打开 PowerShell 并替换为你的 Python 3.11 路径：

```powershell
$Python311 = "C:\Python311\python.exe"
& $Python311 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --use-feature=truststore -r src\requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe src\Vendi-Score_mcp.py
```

最后一条命令将启动面向兼容客户端的 stdio MCP 服务。客户端配置与完整参数说明见 [USAGE.md](USAGE.md)。

## 工具清单与实测数值对照

| MCP 工具名 | 未修改的官方科学函数 | 输入参数 |
| --- | --- | --- |
| `vendi_score_similarity` | `vendi.score_K` | 有限对称半正定核矩阵 `K`；可选 `q`、`p`、`normalize` |
| `vendi_score_embeddings` | `vendi.score_dual` | 已提供的数值向量矩阵 `X`；可选 `q`、`normalize` |

调用示例参数：`{"X": [[1,0],[1,0],[0,1]], "q": 1}`（明确为人工构造的数值向量，而非模型生成的嵌入）。

| 测试用例 | 原函数输出 | 实际 MCP 调用输出 |
| --- | ---: | ---: |
| 官方 README 核矩阵，`q=1` | `2.1573004833739833` | `2.1573004833739833` |
| 官方 README 核矩阵，`q=2` | `1.9480519480519483` | `1.9480519480519483` |
| 含重复样本的数值向量，`q=1` | `1.8898815748423097` | `1.8898815748423097` |
| 含重复样本的数值向量，`q=2` | `1.7999999999999998` | `1.7999999999999998` |
| 三个正交样本，`q=1` | `2.9999999999999996` | `2.9999999999999996` |
| 三个完全相同样本，`q=1` | `1.0000000000000013` | `1.0000000000000013` |

每次成功调用都会将完整输入、原生标量结果、源码溯源信息与原始警告写入独立结果文件，并返回该文件的绝对路径。

## 验证报告与可复现证据

- **81 项独立测试**全部通过；开发期真实 stdio 验证覆盖 **33 次成功调用**与 **38 次预期错误拦截**。
- 源码工程、独立洁净环境、独立解压的最终发行版 ZIP 均分别通过 **18 项正式 MCP 验收用例**。
- 独立解压 ZIP 额外通过 **13 项科学数值比对**与 **5 项预期错误测试**，与官方原函数的**最大数值误差为 0**。
- [Paper2Agent](https://github.com/Liuenzecs/paper2agent-workbench) CLI 同步完成了 **7 次真实 MCP 调用**与 **1 次预期错误验收**。
- 仓库完整归档了所有可追溯报告：[原生参考输出](notebooks/vendi_reference/reference.json)、[独立验证报告](reports/verification-vendi_metrics.json)、[ZIP 安装与调用验收](reports/delivery-validation.json) 以及 [CLI 实测证据](reports/product-cli-validation.json)。

公开版报告仅对本机工作站路径字符串进行了脱敏，所有数值负载、报错与科学计算结果均原样保留。[发布溯源清单](reports/publication-provenance.json) 记录了原始文件与公开副本的哈希对照；归档报告中的路径仅作为溯源元数据，本地新运行会写入当前机器的实际路径。

在本地运行完整独立验证套件：

```powershell
.\.venv\Scripts\python.exe -m pip install --use-feature=truststore -r requirements-dev.txt
$env:VENDI_VERIFICATION_OUTPUT = Join-Path (Get-Location) "tests\results\local-run"
.\.venv\Scripts\python.exe -X utf8 -m pytest tests\code\vendi_metrics\test_vendi_score_similarity.py tests\code\vendi_metrics\test_vendi_score_embeddings.py -q
New-Item -ItemType Directory -Force tests\logs | Out-Null
.\.venv\Scripts\python.exe -X utf8 tests\code\vendi_metrics\verify_stdio.py
```

stdio 验证脚本有意拒绝覆盖已有的 `tests/results/vendi_metrics/stdio-v1` 证据目录；如需重跑，请先保留或移走该目录。

## 范围与已知限制

- 官方原函数缺少类型注解，静态自动转换工具会拒绝直接转换；本仓库补充了人工审核的类型适配器并独立测试，未修改底层科学算法。
- 显式拒绝 `q=0`：锁定版本的官方全 1 核矩阵虽数学秩为 1，但因极小正特征值浮点舍入误差会返回 2。本仓库忠实保留原始数值行为，极小正数 `q` 同样存在数值敏感性。
- 支持有限正数 `q` 与字面量 `"inf"`；非法矩阵形状、非有限数值、非法概率分布、非法核矩阵及零向量均会被明确拦截。
- 验证范围仅限这两个数值函数，不涵盖模型训练、特征提取、数据集或整篇论文的基准实验复现。
- 禁止模型导入与禁用 GPU 可见性仅作为运行范围护栏，不构成安全沙箱。
- 本仓库是 [Paper2Agent](https://github.com/Liuenzecs/paper2agent-workbench) 实践阶段产出的聚焦型 Vendi Score MCP 示例，不包含完整工作台网页应用或任何个人论文库。

## 学术引用

如在科研工作中使用 Vendi Score 多样性指标，请引用 AISTATS 2024 原论文：

```bibtex
@inproceedings{pasarkar2024cousins,
  title={Cousins Of The Vendi Score: A Family Of Similarity-Based Diversity Metrics For Science And Machine Learning},
  author={Pasarkar, Amey P. and Dieng, Adji Bousso},
  booktitle={Proceedings of the 27th International Conference on Artificial Intelligence and Statistics (AISTATS)},
  volume={238},
  pages={3808--3816},
  year={2024},
  publisher={PMLR}
}
```

## 开源许可

适配器与文档采用 **MIT** 许可（见 [LICENSE](LICENSE)）。上游科学计算源码保留其原有 MIT 声明，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
