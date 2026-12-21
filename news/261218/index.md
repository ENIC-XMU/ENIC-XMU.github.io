---
title: 课题组1篇论文被机器学习三大会之一ICLR'2027接收
date: 2026-12-18
tag: 论文发表
abstract: 祝贺课题组刘启川、郑晨枫、张辰涛等同学在ICLR'2027上发表图检索增强生成工作（知识增强智能体体系关键技术之一）！ICLR'2027会议全称为The Fifteenth International Conference on Learning Representations，在CCF学术推荐列表中被认定为A类会议。
---
&emsp;&emsp;祝贺课题组刘启川、郑晨枫、张辰涛等同学在ICLR'2027上发表图检索增强生成工作！

&emsp;&emsp;ICLR'2027会议全称为The Fifteenth International Conference on Learning Representations，在CCF学术推荐列表中被认定为A类会议。ICLR'27将于2027年4月26日至30日在美国加利福尼亚州旧金山举行。

---

- 论文标题：Guess First, Correct the Rest: Graph Speculative Retrieval for Multi-hop Reasoning
- 录用类型：ICLR 2027
- 论文作者：Qichuan Liu, Chenfeng Zheng, Chentao Zhang, Tianke Xiang, Yuxuan Hu, Qinggang Zhang, and Zhihong Zhang*
- 完成单位：厦门大学，吉林大学

![g_speculator](news/261218/featured.jpg)


- 论文简介：图检索增强生成（GraphRAG）系统虽然借助图结构捕捉更多知识关联，但仍受限于图质量不佳的问题，存在两大核心缺陷：（1）冗余的检索结果：图中噪声过多，难以定位相关证据；（2）有偏的检索路径：固化的图结构无法与推理过程动态适配。这本质上是由于现有 GraphRAG系统难以突破图构建的质量瓶颈，因此需要一种灵活的检索策略，减少无目的的图遍历。基于此，本文提出G-Speculator，该方法在图上试探性推测线索，以此引导多跳检索。具体包含两大模块：（1）假设知识图谱构建：采用轻量模型将文本段落序列化为实体–关系序列，构建假设知识图谱（HypoKG）。该图谱保留上下文语序，作为推测式检索的语言先验；（2）推测驱动的段落检索：在HypoKG上持续定位线索、推测桥接实体以获取多跳证据，同时借助思维链（CoT）判断证据是否充足，并调整检索方向。在四个数据集上开展的大量实验表明，G-Speculator优于当前最优的基线方法，验证了该方法在实际场景中的可用性。



# 供稿：刘启川
