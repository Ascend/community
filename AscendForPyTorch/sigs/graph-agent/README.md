# GraphAgent SIG

## 概述

GraphAgent SIG 是面向昇腾 NPU 上图模式与多智能体（LLM Agent）技术方向的特别兴趣小组，聚焦 torch.compile/Dynamo/FX graph 等图模式技术的优化，以及多智能体驱动的算子生成、图融合与编译后端方向，目标是在昇腾平台上打通从计算图捕捉、图变换优化到高性能代码生成的全链路。

本方向与 Ascend for PyTorch Graph Mode SIG 在图捕捉与编译优化上保持协同：GraphAgent SIG 侧重以 LLM Agent 驱动的自动化算子生成与图融合，以及独立的图编译后端探索（背景可参考 RFC：https://gitcode.com/Ascend/pytorch/issues/7151 ）。

本 SIG 面向算子开发工程师、编译与图优化开发者、大模型推理性能优化工程师，以及高校实验室和行业企业，围绕昇腾平台建设开放、可复现的图模式与 Agent 驱动优化生态。

## 愿景与目标

### 愿景

面向昇腾平台上的真实训练与推理场景，建设自动化、开放易用、可复现的图模式优化与算子生成体系。

## 工作目标

- 推动 torch.compile/Dynamo/FX graph 图模式在昇腾 NPU 上的捕捉成功率、优化深度与执行性能持续提升；
- 建设多智能体（LLM Agent）驱动的算子自动生成、图融合与编译后端技术体系，沉淀可复现的样例与中文文档；
- 维护 SIG 相关仓库、Issue、Pull Request、技术文档和社区协作流程；
- 联合高校、科研机构、行业企业和社区开发者，共同推进昇腾图模式与 Agent 优化生态建设。

## 职责与范围

GraphAgent SIG 建设核心仓库，覆盖图模式优化、Agent 驱动的算子生成与编译后端方向。

### 核心仓库

| 仓库 | 职责范围 |
| --- | --- |
| [MindSDK-GraphAgent](https://gitcode.com/ascend/MindSDK-GraphAgent) | 昇腾 NPU 上图模式（torch.compile/Dynamo/FX graph）优化与多智能体驱动的算子生成、图融合、编译后端开源仓 |
| [Ascend/pytorch](https://gitcode.com/Ascend/pytorch) | TorchNPU 图模式编译入口所在仓；本 SIG 的独立 compile 后端（graphagent backend）以该仓为协作落点，相关文档与 backend 生态随该仓演进 |

## 协作边界

- 本 SIG 聚焦图模式优化与 Agent 驱动的算子生成、图融合、编译后端技术路线；
- 基础算子、驱动、编译、运行时及基础系统能力依托社区现有项目和相关 SIG（如 Ascend for PyTorch Graph Mode SIG）。

## 成员

### Maintainer 列表

- 黄诗磊 [@u011801161](https://gitcode.com/u011801161), *huangshilei3@huawei.com*
- 陈睿敏 [@rmch](https://gitcode.com/rmch), *chenruimin2@huawei.com*
- 宋欣 [@Atomo](https://gitcode.com/Atomo), *love.song@huawei.com*

### Committer 列表

- 黄诗磊 [@u011801161](https://gitcode.com/u011801161)
- 崔良铖 [@LucciC](https://gitcode.com/LucciC)
- 戴芙 [@daifu](https://gitcode.com/daifu)
- 李雄 [@li-da-xiong](https://gitcode.com/li-da-xiong)
- 李浩 [@lihao_huawei](https://gitcode.com/lihao_huawei)
- 易浩 [@yihao1234](https://gitcode.com/yihao1234)
- 李一凡 [@liyifan610](https://gitcode.com/liyifan610)
- 龙万彬 [@spangebobo](https://gitcode.com/spangebobo)

## License

SIG 所属仓库采用 Apache License 2.0。所引用的上游模型、数据集及第三方组件遵循其各自许可证，并在对应仓库的 LICENSE 或 NOTICE 文件中进行说明。
