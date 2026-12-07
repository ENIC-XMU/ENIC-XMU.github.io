---
title: 课题组2篇论文被人工智能顶会AAAI'2027接收
date: 2026-12-01
tag: 论文发表
abstract: 祝贺课题组胡靖伟、黄日、陈宇耀、刘启川、石伟宁、杨朝斌等同学在AAAI'2027上发表区域充电站负载预测和储能电池电解液性质预测相关工作！AAAI会议全称为Association for the Advancement of Artificial Intelligence，在CCF学术推荐列表中被认定为A类会议。
---
&emsp;&emsp;祝贺课题组胡靖伟、黄日、陈宇耀、刘启川、石伟宁、杨朝斌等同学在AAAI'2027上发表区域充电站负载预测和储能电池电解液性质预测相关工作！

&emsp;&emsp;AAAI会议全称为Association for the Advancement of Artificial Intelligence，在CCF学术推荐列表中被认定为A类会议。AAAI'2027将于2027年2月16日至23日于加拿大蒙特利尔召开。

---

- 论文标题：STraN: Load Forecasting for Region Mobile EV Charging via Spatio-Temporal Transition-Aware Network
- 录用类型：AAAI 2027
- 论文作者：Jingwei Hu, Ri Huang, Yuyao Chen, Qichuan Liu, Weining Shi, Zhihong Zhang*
- 完成单位：厦门大学

![STraN框架示意图](news/261201/diagram_stran.png)

- 论文简介：准确预测区域电动汽车充电站的负荷对于智能出行与交通系统至关重要。现有的动态时空图依赖历史结构惯性，难以适应充电站部署或维护等外生变化，从而在动态场景中损害了预测精度。为应对这一挑战，我们提出了一种时空转变感知网络（STraN）。STraN 不采用从长历史序列中提取结构演化或将连续图快照独立处理的方式，而是通过两阶段动态异构图框架，将拓扑变化显式建模为相邻快照之间的局部状态转变。这种转变感知设计通过联合建模内部物理邻接图与外部语义关联图，并结合因果约束的信息传播来实现，使模型能够捕捉随时间变化的拓扑转变和动态节点依赖关系。我们提供了一个来自厦门市的两年期电动汽车充电综合数据集，并使用该数据集与公开数据集进行了广泛的实验评估。在不同数据集上的实验结果证实，STraN 优于所有基线方法，至少实现 5.42% 的 RMSE 降低，验证了转变感知图建模对动态系统的有效性。

---

- 论文标题：SPHERE: Spectral Prior Guided Hypergraph Expert Routing for Electrolyte Property Prediction
- 录用类型：AAAI 2027
- 论文作者：Ri Huang, Jingwei Hu, Yuyao Chen, Chaobin Yang, Qichuan Liu, Weining Shi, Zhihong Zhang*
- 完成单位：厦门大学

![SPHERE框架示意图](news/261201/diagram_sphere.png)

- 论文简介：准确预测电解液配方的性质（例如电导率、黏度等），对电池电解液的筛选与设计具有重要意义。这些性质受多种组分及其相互作用共同影响，而现有模型通常独立表征各组分，或仅建模两两之间的相互作用，难以直接刻画多体相互作用。同时，现有公开电解液数据集的性质值往往呈长尾分布。以电导率为例，样本多集中在低值区间，高电导率配方样本较少，常规长尾学习方法难以识别其中少见的相互作用模式。针对这两个问题，论文提出了谱先验引导的超图专家路由框架 SPHERE。该框架以分子功能片段为节点，依据化学知识构建静态超图，显式表征多个片段之间的相互作用。在超图信息传播过程中，模型利用由谱残差先验引导的专家路由，为不同配方动态构建超边，从而捕捉长尾样本中少见的多体相互作用。实验结果表明，SPHERE 在实验电导率、计算电导率和实验黏度三个数据集上的预测表现均优于对比方法。

# 供稿：胡靖伟，黄日
