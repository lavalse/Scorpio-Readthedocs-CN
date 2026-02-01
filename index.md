# Scorpio Broker

Scorpio Broker 实现了 **NGSI-LD API**，通过该 API，使上下文数据的生产者（Context Producer）与消费者（Context Consumer）之间能够相互交互。

例如，在一个典型的基于 IoT 的房间场景中，会连接多种传感器，如温度传感器、光照传感器等。这些传感器的数据被传送到一个中央应用系统，该系统使用这些传感器的输出数据并作为数据消费者存在。这样的中央应用系统可以有多种使用场景，而 **Scorpio** 正是用于支撑这类场景的系统。

---

## NGSI-LD 与数据建模

Scorpio 使用 **NGSI-LD API 及其信息模型**，将实体（Entity）及其属性（Property）和关系（Relationship）进行建模，从而形成一个**以实体为节点的属性图（Property Graph）**。

通过这种方式，可以：

- 发现实体（discover entities）
- 沿着实体之间的关系进行遍历（follow relationships）
- 根据属性、关系及相关的元信息进行过滤查询

对于那些 **无法直接用 NGSI-LD 表达的数据**（例如视频流、3D 模型等），可以在模型中添加链接（link），使消费者能够直接访问这些外部数据资源。

通过这种方式，**Scorpio 实际上为数据湖（Data Lake）提供了一个基于图结构的索引层**。

---

## 查询与分析能力

Scorpio 提供了多种用于查询已存储数据的接口，因此可以非常方便地对数据进行分析，例如用于预测某个生态系统的状态。

**示例：**

在一栋大型建筑中，可能存在多个火灾传感器、温度传感器以及烟雾传感器。当发生一次疑似火灾的报警时，可以通过收集该区域内的火灾数据、温度数据以及烟雾数据进行交叉验证，从而判断这次报警是否为误报。

---

## 事件准确性验证

Scorpio 也可用于判断某一事件数据的准确性。

**示例：**

在一辆自动驾驶汽车中，车辆速度可以通过多种方式获得，例如：

- GPS
- 速度摄像头
- 车速表

Scorpio 的内部数据存储方式支持第三方应用直接使用这些数据，对不同来源的速度信息进行比对，从而评估数据的准确性，并识别可能存在故障的设备。

---

## 用例示意图

![](https://scorpio.readthedocs.io/en/latest/_images/useCaseDiagram.png)


---

### Introduction（介绍）

### 1. Introduction

---

### Beginner Guide（初学者指南）

1. Basic Guide（基础指南）
2. System Setup Guide（系统设置指南）
3. Starting Scorpio via docker-compose（通过 docker-compose 启动 Scorpio）
4. Configuration Parameters（配置参数）
5. Building Scorpio from source（从源码构建 Scorpio）
6. MQTT Notifications（MQTT 通知）

---

### FIWARE NGSI-LD API Walkthrough  
（FIWARE NGSI-LD API 使用指南）

1. Introduction（介绍）
2. Entity creation（实体创建）
3. Querying & receiving entities（查询与接收实体）
4. Updating an entity & appending to an entity（更新实体与向实体追加属性）
5. Subscriptions（订阅）
6. Batch operations（批量操作）
7. Context Registry（上下文注册表）

---

### Developer Guide（开发者指南）

1. Developer Installation Guide（开发者安装指南）
2. System Requirements（系统需求）
3. Error Handling in Scorpio（Scorpio 中的错误处理）
4. Security in Scorpio（Scorpio 的安全机制）
5. Hello World example（Hello World 示例）
6. Multi-value Attribute（多值属性）
7. Batch Operation（批量操作）
8. Multi-Tenant Support（多租户支持）
9. Aggregated Temporal Representation of Entity（实体的聚合时序表示）
10. CONCISE REPRESENTATION（简洁表示）
11. Context Hosting（上下文托管）
12. Multi Typing（多类型支持）
13. Implicit Attribute by q（通过 q 参数隐式属性）
14. Context Broker Federation（上下文代理联邦）
15. Merge Patch Operation（合并补丁操作）
16. Previous Value Support（历史值支持）
17. Replace Operation（替换操作）
18. Follow Relationships in a Query（在查询中跟随关系）
19. VocabularyProperty Support（VocabularyProperty 支持）
20. Explicit @context in Subscriptions（在订阅中显式指定 @context）
21. Integrate Scorpio Broker with NGSI-LD Based IoT Agent  
（将 Scorpio Broker 与基于 NGSI-LD 的 IoT Agent 集成）
22. Start Up（启动）
23. Integrate Scorpio Broker with LoRaWAN IoT Agent  
（将 Scorpio Broker 与 LoRaWAN IoT Agent 集成）

---

### Advanced User Guide（高级用户指南）

1. Architecture（架构）
2. Deployment Architecture（部署架构）
3. Operation flows（运行流程）
4. Contribution guidelines（贡献指南）
5. Getting a docker container（获取 Docker 容器）
6. Config parameters for Scorpio（Scorpio 的配置参数）
7. Troubleshooting（故障排查）

---

### Kubernetes

1. Deployment Guide for Scorpio Broker on Kubernetes  
（在 Kubernetes 上部署 Scorpio Broker 的指南）
