# GNN SIG

## 概述

GNN SIG（Graph Neural Network SIG）是面向图神经网络领域的特别兴趣小组，覆盖电力、电网、交通、金融等垂直场景中的图计算与图学习需求，聚焦图神经网络在昇腾平台上的算子开发、模型适配、训推优化与行业落地。

本 SIG 面向图计算算法工程师、图神经网络研究者、电力与电网行业 AI 应用开发者、算子开发与部署开发者，以及高校实验室和行业企业，围绕昇腾平台建设开放易用、可复现、可迁移的图神经网络 AI 应用生态。沉淀业界主流图神经网络模型在昇腾平台上的算子库与训推样例。

## 愿景与目标

### 愿景

面向图神经网络的真实行业场景，建设开放易用、可复现、可迁移的图神经网络。

## 工作目标

- 推动业界主流图神经网络模型在昇腾平台上完成算子适配、训练、推理和部署，沉淀可复现的样例与中文文档；
- 建立覆盖图卷积（GCN）、图注意力（GAT）、图采样与聚合（GraphSAGE）、异构图网络（HAN）、图自编码器（GAE）等主流图神经网络算子的技术体系；
- 聚焦电力与电网行业场景，推动图神经网络在拓扑辨识、故障诊断、负荷预测等典型任务中的落地验证；
- 通过性能优化与多框架兼容（PyG、DGL 等），降低图计算用户使用门槛，拓展行业应用覆盖；
- 维护 SIG 相关仓库、Issue、Pull Request、技术文档和社区协作流程；
- 联合高校、科研机构、行业企业和社区开发者，共同推进昇腾图神经网络 AI 生态建设。

## 职责与范围

GNN SIG 建设核心仓库，覆盖图神经网络算子开发、模型训推和行业场景落地。

### 核心仓库

| 仓库 | 职责范围 |
| --- | --- |
| [pyg-ascend](https://gitcode.com/ascend/pyg-ascend) | Ascend 适配pytorch-geometric（简称PyG）开源仓，包括主流GNN模型在昇腾NPU训推、图处理策略与物理后处理等 |

## 协作边界

- 本 SIG 聚焦图神经网络领域的技术路线、算子适配、模型训推、评测规范和真实行业场景验证；
- 基础算子、驱动、编译、运行时及基础系统能力依托社区现有项目和相关 SIG；

## 成员

### Maintainer 列表

- 范翱翔 [@fanax](https://gitcode.com/fanax), *fanaoxiang@huawei.com*
- 程黎明 [@huatee](https://gitcode.com/huatee), *chengliming@huawei.com*
- 张新家 [@zZ18566236246](https://gitcode.com/zZ18566236246), *zhangxinjia@huawei.com*

### Committer 列表

- 岳东立 [@y00776512](https://gitcode.com/y00776512), yuedongli1@huawei.com
- 王永俊 [@wangyongjun](https://gitcode.com/wangyongjun), *wangyongjun7@huawei.com*
- 袁都佳 [@dodo10](https://gitcode.com/dodo10), *yuandujia1@huawei.com*

其他 Committer 将在完成 GitCode 账号注册、CLA 签署和角色确认后，按照社区治理流程逐步补充。

## 社区运作

### 会议组织

- 公开会议频率：北京时间，月度例会，每月最后一周周五上午 10:00~11:00；
- 议题申报及会议纪要：会前一天截止申报议题，会后三天内归档会议纪要。

例会主要跟踪以下内容：

- SIG 仓库建设与技术路线；
- 算子开发、适配和合入进展；
- Issue 和 Pull Request 处理情况；
- Benchmark 和行业场景建设；
- 社区贡献者及成员增补；
- 与社区其他 SIG 的协同事项。

## 贡献指南

欢迎高校、科研机构、行业企业和个人开发者参与 GNN SIG 共建。

社区成员可以通过以下方式参与：

- 在相关仓库提交 Issue，反馈问题、需求或改进建议；
- 提交 Pull Request，贡献代码、文档、算子样例和测试用例；
- 参与 SIG 例会，讨论技术路线、接口规范和项目进展；
- 贡献图神经网络领域的适配方案和实际案例；
- 参与昇腾平台上的算子迁移、性能分析和优化工作。

## License

SIG 所属仓库采用 Apache License 2.0。所引用的上游模型、数据集及第三方组件遵循其各自许可证，并在对应仓库的 LICENSE 或 NOTICE 文件中进行说明。
