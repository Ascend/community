# Ascend for PyTorch Graph Mode SIG

## 简介

欢迎来到Ascend for PyTorch Graph Mode SIG！我们致力于提升Torch\-NPU在高性能计算场景下的执行效率。我们聚焦于 Dynamo、Inductor、NPUGraph等核心技术，旨在通过自动化的图捕捉与编译优化技术，弥合“易用性”与“高性能”之间的鸿沟。

***

## 仓库列表

| **名称**     | **领域** | **介绍**           |
|------------|--------|------------------|
| Ascend/pytorch | 图模式    | 对标原生pytorch图模式实现；含 `benchmarks/` 图模式性能与精度基准 |

## 工作目标

* **图捕捉技术 \(Graph Capture\):** 优化 `torch.compile` 的捕捉成功率，解决动态形状（Dynamic Shapes）与 Python 副作用导致的 Graph Break 问题。

* **编译器后端接入 \(Compiler Backends\):** 负责将 PyTorch 图映射到特定硬件架构（如 NPU/GPU）的算子融合与代码生成，涵盖triton/mlir/dvm等多个后端，确保融合前后精度一致性、性能提升。

* **性能基准测试:** 维护针对大模型（LLM）和主流视觉模型的图模式性能基准（Benchmarking）。

***

## 联系方式

### 工作例会

- 会议时间：一周一次例会，每周二下午15:00\-16:00。
- 会议链接：请查看[会议日历](https://meeting.ascend.osinfra.cn/?sig=sig-graph-mode)
- 会议纪要：[Etherpad](https://etherpad.ascend.osinfra.cn/p/sig-graph-mode)

***

## SIG成员

### Maintainer

- 李晶([li_jing_hw](https://gitcode.com/li_jing_hw)) [lijing202@huawei.com](mailto:lijing202@huawei.com)

- 叶子纯([zichun_ye](https://gitcode.com/zichun_ye)) [zichun.ye@huawei.com](mailto:zichun.ye@huawei.com)

### Committer

- 楚浩田([htchu](https://gitcode.com/htchu)) [chuhaotian2@huawei.com](mailto:chuhaotian2@huawei.com)

- 陈睿敏([rmch](https://gitcode.com/rmch)) [chenruimin2@huawei.com](mailto:chenruimin2@huawei.com)

- 戴芙([daifu1234567](https://gitcode.com/daifu1234567)) [daifu2@huawei.com](mailto:daifu2@huawei.com)

- 余坚峰 [yujianfeng5@huawei.com](mailto:yujianfeng5@huawei.com)
