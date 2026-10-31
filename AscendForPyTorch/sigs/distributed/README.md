# Ascend for PyTorch Distributed SIG

## 简介

欢迎来到 Ascend for PyTorch Distributed SIG！我们是聚焦于 TorchNPU 分布式并行技术适配与优化的技术团队，致力于在昇腾 NPU 硬件底座上，围绕 PyTorch 分布式训练框架（torch.distributed）构建高效、易用、可扩展的并行训练能力，为大语言模型、多模态模型和强化学习等场景提供极致性能体验。

***

## 仓库列表

| **名称** | **领域** | **介绍** |
|----------|----------|----------|
| [Ascend/pytorch](https://gitcode.com/Ascend/pytorch) | 分布式 | TorchNPU 分布式模块源码仓，覆盖 HCCL 集合通信后端适配、分布式进程启动（`torch_npu.distributed.run`）、DTensor/DeviceMesh 并行编排、Distributed Checkpoint 等能力的 NPU 适配与优化 |
| [Ascend/torchtitan-ascend](https://gitcode.com/Ascend/torchtitan-ascend) | 训练加速 | TorchTitan 的昇腾 NPU 适配版本，跟随上游社区持续演进，提供 PyTorch 原生大模型训练在昇腾 NPU 上的加速特性与最佳实践样例 |
| [Ascend/torchft-ascend](https://gitcode.com/Ascend/torchft-ascend) | 可靠性 | TorchFT 的昇腾 NPU 适配版本，跟随上游社区持续演进，提供单步级别的容错（Per-step Fault Tolerance）技术，实现运行时训练快恢 |

***

## 技术方向

1. **昇腾 NPU 集合通信底座与弹性训练**：覆盖 HCCL 后端适配、P2P 通信优化、分布式进程启动（`torch_npu.distributed.run`）、rendezvous 组网与 Elastic Training 弹性机制，为上层各类并行策略提供高效、稳定的通信与调度底座。

2. **数据并行与显存优化**：聚焦 DDP 适配与 FSDP 深度优化，通过内存缓存复用、non-blocking 拷贝、反向重计算通信消除等昇腾定制化增强，显著降低大模型训练显存占用并提升数据并行吞吐量。

3. **张量并行与混合并行编排**：基于 DTensor 与 DeviceMesh，为 Torch 原生和昇腾 NPU 自定义算子（融合注意力、MoE 等）注册分片策略，支撑张量并行（TP）、序列并行（SP）、流水线并行（PP）、上下文并行（CP）等混合并行策略在 NPU 集群上的自动切分与统一编排。

4. **分布式状态管理与远程执行**：覆盖 Distributed Checkpoint（DCP）分片保存/加载、断点续训，以及 RPC 框架 NPU 后端适配，服务大模型长周期训练的容错恢复与分布式异步通信需求。

## 愿景与目标

SIG 为上述领域的专家、爱好者提供了一个交流、合作的平台。我们的愿景是打造昇腾 NPU 上世界领先的 PyTorch 分布式并行训练体验。具体目标有两个：

1. 持续提升 PyTorch 在昇腾 NPU 上的分布式训练性能与易用性，实现对主流大模型训练框架的无缝兼容。

2. 结合昇腾硬件特性，孵化业界领先的并行优化技术，助力构建高效能大模型训练底座。

***

## 联系方式

### 1. 工作例会

- 会议时间：每周四 16:00-17:00（UTC+08:00，北京时间）。
- 会议链接：请查看[会议日历](https://meeting.ascend.osinfra.cn/?sig=sig-distributed)
- 会议纪要&签到：[Etherpad](https://etherpad.ascend.osinfra.cn/p/sig-distributed)

### 2. 技术研讨与设计评审

* 组织专题技术分享（如某个 PR 的设计细节、并行训练优化方案）。

* 开展 RFC（Request for Comments）讨论，对重大设计或功能进行社区评审。

### 3. Issue 跟进与 PR 评审

* 定期梳理 Issue / Pull Request。

* 组织 Maintainer 和 Committer 团队进行 PR Review。

* 对外公开 Review 记录和决议，保持透明。

### 4. 社区沟通与对外分享

* 维护讨论渠道（如 GitCode Issue、邮件列表、微信群、社区论坛等）。

* 不定期举办社区 Meetup、分享会，分享 SIG 进展与行业、科研成功经验。

***

## 如何参与

* 在上述仓库提交 Issue 或 Pull Request，参与分布式功能的讨论与开发；

* 参加 SIG 工作例会（会议日历见上文），了解最新进展、参与技术讨论；

* 参与 RFC 评审与技术分享，共建昇腾 NPU 分布式训练能力。

***

## SIG成员

### Maintainer

- 任峪瑾([renyujin](https://gitcode.com/renyujin)) [renyujin1@huawei.com](mailto:renyujin1@huawei.com)

- 王嘉霖([wjlflyer](https://gitcode.com/wjlflyer)) [wangjialin21@huawei.com](mailto:wangjialin21@huawei.com)

- 王开盛([kisnwang](https://gitcode.com/kisnwang)) [wangkaisheng2@huawei.com](mailto:wangkaisheng2@huawei.com)

- 史振宇([zhenyu10](https://gitcode.com/zhenyu10)) [shizhenyu5@huawei.com](mailto:shizhenyu5@huawei.com)

### Committer

- 彭竞由([pengjingyou](https://gitcode.com/pengjingyou)) [pengjingyou@huawei.com](mailto:pengjingyou@huawei.com)

- 张森镇([senzhen-town](https://gitcode.com/senzhen-town)) [zhangsenzhen1@huawei.com](mailto:zhangsenzhen1@huawei.com)
