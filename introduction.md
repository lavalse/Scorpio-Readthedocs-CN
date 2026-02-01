# 1. Introduction（介绍）

Scorpio Broker 是一个 **符合 NGSI-LD 标准的上下文代理（Context Broker）**，由 **NEC Laboratories Europe** 与 **NEC India** 共同开发，是 **FIWARE 平台**的一部分。从定位上来说，Scorpio Broker 是 **FIWARE / IoT 平台中的核心组件**。

Scorpio Broker **完整实现了 NGSI-LD API**，该 API 由 **ETSI（欧洲电信标准协会）跨领域上下文信息管理工作组（ETSI ISG CIM）**制定。  
NGSI-LD API 用于实现 **上下文信息（Context Information）** 的管理、访问与发现。

---

## 上下文信息（Context Information）是什么？

上下文信息由以下要素构成：

- **实体（Entity）**  
  例如：一栋建筑（building）
- **属性（Property）**  
  例如：地址、地理位置
- **关系（Relationship）**  
  例如：所有者（owner）

基于这些要素，Scorpio Broker 使应用和服务能够 **在需要的时间、以需要的方式，请求它们所需要的上下文信息**。

---

## NGSI-LD API 提供的核心功能

NGSI-LD API 的功能包括：

- **上下文信息的创建、更新、追加与删除**
- **上下文信息查询**
  - 包括条件过滤
  - 地理范围限定（Geo-Query）
  - 分页（Paging）
- **订阅上下文信息的变化**
  - 并接收异步通知
- **上下文信息源的注册与发现**
  - 支持构建 **分布式（Distributed）** 与 **联邦式（Federated）** 的部署架构

---

## Scorpio Broker 与 FIWARE 的关系

Scorpio Broker 是一个 **FIWARE Generic Enabler（通用使能组件）**。  
因此，它可以作为任何 **“Powered by FIWARE”** 平台的一部分进行集成。

FIWARE 是一个 **经过精选的开源平台组件框架**，这些组件可以与第三方平台组件自由组合，用于加速 **智慧解决方案（Smart Solutions）** 的开发。

---

## 架构设计与技术基础

Scorpio Broker 采用 **基于微服务（Microservice）的架构设计**。

其主版本基于 **Quarkus 框架**构建，与传统 IoT Broker 相比，具有以下优势：

- 更低的内存占用
- 更强的可扩展性
- 更顺畅的跨技术栈集成能力

---

## 基于 NGSI-LD 的 Linked Data 上下文能力

Scorpio Broker 基于 NGSI-LD，提供了一项独特能力：  
**Linked Data Context（链接数据上下文）**。

这一能力使得：

- 每一条消息 / 实体都可以携
