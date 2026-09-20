# Ascend for PyTorch TC & SIG 组织

Ascend for PyTorch 社区由项目技术委员会（Technical Committee，TC）统筹管理，下设多个 Special Interest Groups（SIGs），每个 SIG 负责特定技术领域的开发、维护和社区协作。

## 项目技术委员会（TC）

Ascend for PyTorch 技术委员会（Technical Committee，TC）是项目的技术决策机构，由各领域技术专家组成，统筹项目的技术规划与执行管理，主要职责包括：

* **技术方向决策：** 定义 Ascend for PyTorch 项目的技术发展方向，决策重大技术方案；
* **SIG 治理：** 决策项目中 SIG 的成立和撤销，以及 SIG 的人员任免；
* **制度制定与版本评审：** 制定、修改技术委员会相关制度，并作为版本发布审核的责任主体主导版本发布评审。

TC 成员基于在项目中的技术和代码贡献，从各 SIG Maintainer 中选举产生。详细的运作流程与决策机制请参见[《项目技术委员会（TC）治理章程》](../docs/tc-governance.md)。

### TC 成员

#### 委员

- 郭琦 [guoqi5@huawei.com](mailto:guoqi5@huawei.com)

- 李晶 [lijing202@huawei.com](mailto:lijing202@huawei.com)

- 李佳伟 [lijiawei19@huawei.com](mailto:lijiawei19@huawei.com)

- 苏海波 [suhaibo1@huawei.com](mailto:suhaibo1@huawei.com)

- 王嘉霖 [wangjialin21@huawei.com](mailto:wangjialin21@huawei.com)

- 褚金锦 [chujinjin52@huawei.com](mailto:chujinjin52@huawei.com)

- 张任伟 [zhangrenwei1@huawei.com](mailto:zhangrenwei1@huawei.com)

- 刘波 [robell.liu@huawei.com](mailto:robell.liu@huawei.com)

- 曹海军 [caohaijun3@huawei.com](mailto:caohaijun3@huawei.com)

- 杨开昕 [yangkaixin1@huawei.com](mailto:yangkaixin1@huawei.com)

- 秦传瑜 [qinchuanyu@huawei.com](mailto:qinchuanyu@huawei.com)

- 薛鹏 [xuepeng4@huawei.com](mailto:xuepeng4@huawei.com)

- 张海俊 [hjzhang4@iflytek.com](mailto:hjzhang4@iflytek.com)

- 王涛 [wangtao123@huawei.com](mailto:wangtao123@huawei.com)

- 黄桂军 [huangguijun@huawei.com](mailto:huangguijun@huawei.com)

#### 列席成员

- 倪宁曦 [niningxi@huawei.com](mailto:niningxi@huawei.com)

- 王神迪 [wangshendi@huawei.com](mailto:wangshendi@huawei.com)

- 何青林 [heqinglin4@huawei.com](mailto:heqinglin4@huawei.com)

- 陈梦云 [chenmengyun1@huawei.com](mailto:chenmengyun1@huawei.com)

- 李文 [liwen120@huawei.com](mailto:liwen120@huawei.com)

- 欧国琴 [ouguoqin@huawei.com](mailto:ouguoqin@huawei.com)

- 俞佳程 [yujiacheng2@huawei.com](mailto:yujiacheng2@huawei.com)

- 曹锦业 [caojinye@huawei.com](mailto:caojinye@huawei.com)

- LEE JIHAE [lee.jihae1@huawei.com](mailto:lee.jihae1@huawei.com)

- 宗泽升 [zongzesheng@huawei.com](mailto:zongzesheng@huawei.com)

## Special Interest Groups（SIGs）

SIG 是 Ascend for PyTorch 社区中聚焦特定技术领域的工作组，在 TC 的统筹下负责对应领域的开发、维护和社区协作。以下是当前所有 SIG 的列表，点击 SIG 名称可查看详细说明。

| SIG名称                                | 简要描述                                                                                                   |
|--------------------------------------|--------------------------------------------------------------------------------------------------------|
| [Core](sigs/core/README.md)               | 聚焦于昇腾 NPU 平台上的 PyTorch 核心适配层开发，负责 `TorchNPU` 扩展库及其算子插件 `OpPlugin` 的设计、实现与维护。                           |
| [Distributed](sigs/distributed/README.md) | 致力于在昇腾 NPU 硬件底座上，围绕 PyTorch 分布式训练框架（torch.distributed）构建高效、易用、可扩展的并行训练能力，为大语言模型、多模态模型和强化学习等场景提供极致性能体验。 |
| [Graph Mode](sigs/graph-mode/README.md)   | 聚焦于 Dynamo、Inductor、NPUGraph 等核心技术，旨在通过自动化的图捕捉与编译优化技术，弥合“易用性”与“高性能”之间的鸿沟。                              |
| [Usability](sigs/usability/README.md)     | 致力于推动 Ascend for PyTorch 易用性体验提升，包含文档、教程、案例等。                                                          |

## 如何参与

* 每个 SIG 都有自己的例会、邮件列表和贡献指南，点击上表中的 SIG 名称可查看详细的工作目标、联系方式及参与方式。
* 项目级成员与 SIG 框架配置见 `org-info.yaml`，各 SIG 的仓库权限配置见对应 SIG 目录下的 `sig-info.yaml`，变更均需通过 PR 提交。
* 所有贡献请遵循 Ascend 社区的[《协作指南》](../docs/role-guidance.md)与[《社区行为规范》](../docs/contributor/code-of-conduct.md)。
