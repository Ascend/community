
# 昇腾Ascend开源软件仓库

面向开发者提供基于华为昇腾Ascend AI处理器的应用使能、训推加速、集群管理、工具链等全栈开源软件，让开发者可以便捷高效的编写在昇腾Ascend硬件设备上运行的人工智能应用程序。

<table style="width:100%">
  <tr>
    <th style="text-align:center;"><span style="font-size:17px;">项目简介</span></th>
  </tr>
  <tr>
    <td>
      <span style="font-size:16px"><a href="https://gitcode.com/Ascend/AscendNPU-IR">AscendNPU IR</a> - 基于 MLIR 构建的，面向昇腾亲和算子编译时使用的中间表示</span>
      <br>
    </td>
  </tr>
  <tr>
    <td>
      <span style="font-size:16px">Ascend for PyTorch</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/pytorch">TorchNPU</a> - 基于昇腾NPU的PyTorch适配插件</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/op-plugin">OpPlugin</a> - TorchNPU的算子适配插件</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/torchtitan-ascend">TorchTitan Ascend</a> - TorchTitan的昇腾NPU适配扩展，支持大模型分布式训练</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/torchao-ascend">TorchAO Ascend</a> - TorchAO的昇腾NPU适配扩展，支持量化训练与推理</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/torchft-ascend">TorchFT Ascend</a> - TorchFT的昇腾NPU适配扩展，支持分布式容错训练</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/taco">TACO</a> - PyTorch的昇腾NPU自定义算子扩展包</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/torchair">TorchAir</a> - TorchNPU的图模式能力扩展库</span><br>
    </td>
  </tr>
  <tr>
    <td>
      <span style="font-size:16px">MindIE</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindIE-SD">MindIE SD</a> - 视图生成推理模型套件</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindIE-LLM">MindIE LLM</a> - 大语言模型推理组件</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindIE-Motor">MindIE Motor</a> - 面向通用模型场景的推理服务化框架</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindIE-Turbo">MindIE Turbo</a> - 大语言模型推理引擎加速插件库</span><br>
    </td>
  </tr>
  <tr>
    <td>
      <span style="font-size:16px">MindSpeed</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindSpeed">MindSpeed Core</a> - 大模型训练加速库</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindSpeed-MM">MindSpeed MM</a> - 大规模分布式训练的多模态大模型套件</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindSpeed-LLM">MindSpeed LLM</a> - 大语言模型分布式训练框架</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindSpeed-RL">MindSpeed RL</a> - 强化学习加速框架</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindSpeed-Core-MS">MindSpeed-Core-MS</a> - MindSpore + MindSpeed 的连接组件</span><br>
    </td>
  </tr>
  <tr>
    <td>
      <span style="font-size:16px">MindSDK AI应用软件开发套件</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/RecSDK">Rec SDK</a> - 大规模推荐训推加速库，提供开箱即用的模型和昇腾亲和的加速模块</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/IndexSDK">Index SDK</a> - 基于Faiss开发的昇腾NPU异构检索加速框架，提供高性能的检索</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/DrivingSDK">Driving SDK</a> - 提供了适用于自动驾驶场景、VLA及世界模型的高性能的算子和模型加速接口</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/AgentSDK">Agent SDK</a> - 智能体 Agentic RL 训推框架</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/VisionSDK">Vision SDK</a> - 面向图片和视频视觉分析的SDK，提供了基本的视频、图像智能分析能力及编程框架</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MultimodalSDK">Multimodal SDK</a> - 提供高性能的昇腾设备亲和性接口，加速大模型推理预处理流程</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/RAGSDK">RAG SDK</a> - 面向大语言模型的知识增强开发套件</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MindInferenceService">Mind Inference Service</a> - 提供了模型推理服务，无需复杂的依赖安装，即可快速完成部署</span><br>
    </td>
  </tr>
  <tr>
    <td>
      <span style="font-size:16px">MindStudio</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/mstt">MindStudio Training Tools(msTT)</a> - 提供训练开发中常用的分析迁移工具、精度调试工具、性能调优等工具</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/msit">MindStudio Inference Tools(msIT)</a> - 提供推理开发中常用的模型压缩、模型调试调优等工具</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/msot">MindStudio Operator Tools(msOT)</a> - 提供算子开发中常用的异常检测、算子调试、性能调优等工具</span><br>
    </td>
  </tr>
  <tr>
    <td>
      <span style="font-size:16px">MindCluster</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/mind-cluster">MindCluster</a> - 为训练和推理任务提供集群级解决方案</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/MEF">MEF</a> - 轻量化端边云协同框架，提供边缘节点管理、边缘推理应用生命周期管理等能力</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/OMSDK">OMSDK</a> - 提供快速搭建智能边缘硬件管理平台，自定义构建设备运维系统，简化设备运维部署能力</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/memcache">MemCache</a> - 为LLM推理、GR推理场景设计的高性能分布式KVCache存储引擎</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/memfabric_hybrid">MemFabric</a> - 提供内存池化、高性能的全局内存直接访问的能力</span><br>
      <span style="font-size:16px">・<a href="https://gitcode.com/Ascend/ascend-deployer">ascend-deployer</a> - 提供驱动、固件、CANN等昇腾带内软件以及OS依赖软件，自动下载及安装部署参考的功能</span><br>
    </td>
  </tr>
</table>

## 关于社区

## 参与贡献

  - [社区会议日历](https://meeting.osinfra.cn/ascend)
  - [开源协作指南](./role-guidance.md)
  - [机器人使用指南](https://gitcode.com/Ascend/infrastructure/blob/master/docs/robot/robot%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.md)
  - [FAQ](./FAQ/infra-faq.md)
  - [Code of Conduct](../docs/contributor/code-of-conduct.md)

## 相关链接

- [昇腾社区](https://www.hiascend.com/)
